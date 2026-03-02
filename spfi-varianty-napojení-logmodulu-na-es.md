# Draft - varianty napojení KP/ISSP do log managementu

Všechny navržené metody počítájí s *dočasným* duplicitním logováním, tj. ponecháním původního logovacího mechanismu do doby, než bude plně odladěno napojení na Elasticsearch. Logovací knihovna se rozšíří o novou část dle jedné z níže uvedených variant.

## Varianta \#1 - přímé napojení na Elasticsearch
Logovací modul bude přímo volat Elasticsearch API.  Pro každou událost (nebo bulk událostí) bude voláno "insert" API pro zápis do databáze.

**Výhody / nevýhody:**  

 - \+ jednoduchá implementace 
 - \- závislost na konkrétní technologii databáze (vendor lock-in)
 - \- nutnost řešit situaci, kdy nebude Elasticsearch cluster dostupný (údržba) - musí být implementováno frontou v applikaci, která se ale může přeplnit a způsobit OOM
 - \- není možné přidat ETL nástroje (např. Logstash) pro zpracování a případnou transformaci/obohacení logů před jejich uložením
 - \- architektura není vhodná pro škálování a zpracovávání velkých objemů logů; pro současný stav ale dostačující

**Schéma:**

```
+----------------------------------+
|             SERVER A             |
|----------------------------------|
|                                  |
|  Aplikace KP / ISSP              |
|          │                       |
|          v                       |
|     Logovací modul               |
|        │        │                |
|        │        └──────────────┐ |
|        │                       │ |
+--------│-----------------------│-+
         │                       │
         v                       v

+----------------------+   +------------------+
| Elasticsearch        |   | Legacy databáze  |
| cluster (3 nody)     |   +------------------+
|  ├─ Node 1           |
|  ├─ Node 2           |
|  └─ Node 3           |
+----------------------+
```
---

## Varianta \#2 - napojení přes diskovou cache
Logovací modul bude zapisovat logy jako JSON do log souborů na lokálním disku, jeden záznam na jeden řádek (NDJSON). Soubory budou rotovány např. po 5 minutách. Ze složky je bude načítat lokální služba Winlogbeat (součást ELK stacku) a bude je zasílat do Elasticsearch a po úspěšném zpracování/odeslání je bude mazat.

**Výhody / nevýhody:**  

 - \+ implementace není závislá na žádné technologii/knihovně
 - \+ načítání souborů je možné jakýmkoliv log management řešením
 - \+ implementace je jednoduchá a zápis souborů na disk je spolehlivý
 - \+ log soubory slouží jako cache pro případ nedostupnosti Elasticsearch
 - \+ napojení lze snadno monitorovat v provozním dohledu (alert když počet souborů ve složce je > N)
 - \- přístup je vhodný pouze pro aktuální architekturu IS provozovanou on-premise
 - \- v OS Windows může působit problémy zamykání souborů při konkurenčním přístupu
 - \- cache implementovaná log soubory je zastaralý způsob, nicméně velmi spolehlivý a s minimálními nároky
 - \- uložení dat může být zpožděno o jednotky sekund (např. při rotaci souborů)

**Schéma:**

```
+----------------------------------+
|             SERVER A             |
|----------------------------------|
|                                  |
|  Aplikace KP / ISSP              |
|          │                       |
|          v                       |
|     Logovací modul               |
|        │        │                |
|        │        └──────────────┐ |
|        v                       │ |
|  Lokální adresář (logy)        │ |
|        │                       │ |
|        v                       │ |
|     Winlogbeat                 │ |
+--------│-----------------------│-+
         │                       │
         v                       v

+----------------------+   +------------------+
| Elasticsearch        |   | Legacy databáze  |
| cluster (3 nody)     |   +------------------+
|  ├─ Node 1           |
|  ├─ Node 2           |
|  └─ Node 3           |
+----------------------+
```

---

## Varianta \#3 - napojení přes message broker
Logovací modul bude všechny události publikovat do fronty realizované message broker nástrojem Apache Kafka nebo RabbitMQ. Vzhledem k nižšímu objemu dat doporučujeme použití jednoduššího RabbitMQ.

RabbitMQ bude realizován jako 3-nodový cluster a provozován na stejných serverech jako Elasticsearch. Bude tak odolný proti výpadku jednoho uzlu. 

Logovací modul bude publikovat logy jako JSON zprávy do fronty zpráv (queue). Z tého fronty budou čteny třemi instancemi ETL služby Logstash, které budou implementovany formou *consumer group*, tj. budou se o zprávy dělit a mohou se v případě výpadku jednoho uzlu zastoupit. Toto řešení je velmi robustní a je optimalizováno pro výkon.


**Výhody / nevýhody:**  

 - \+ načítání z message broker je možné téměř jakýmkoliv log management řešením
 - \+ message queue slouží jako cache pro případ nedostupnosti Elasticsearch
 - \+ napojení lze snadno monitorovat v provozním dohledu (velikost fronty)
 - \+ robustní architektura odolná proti výpadku jednoho uzlu (RabbitMQ i Elasticsearch).
 - \+ udržbu lze provádět bezvýpadkově, bude-li odstaven/upgradován vždy právě jeden node
 - \+ architektura připravená na budoucí rozvoj a připravená zpracovávat velké objemy dat
 - \- více technologií může zvyšovat požadavky na údržbu řešení
 - \- více technologii provozovaných na každém uzlu clusteru (RabbitMQ, Logstash, Elasticsearch) znamená vyšší nároky na výpočetní výkon a zvyšuje požadavky na sizing VM
 - \- implementace je závislá na knihovně a napojení na RabbitMQ

**Schéma:**

```
+--------------------------------------+
|               SERVER A               |
|--------------------------------------|
|                                      |
|  Aplikace KP / ISSP                  |
|          │                           |
|          v                           |
|     Logovací modul                   |
|        │               │             |
|        │               └──────────┐  |
+--------│--------------------------│--+
         │                          │
         v                          v
                                    │
                                    v
                              +------------------+
                              |  Legacy databáze |
                              +------------------+
+--------------------------------------------------+
|        ES / MQ CLUSTER (3 uzly)                  |
|--------------------------------------------------|
|                                                  |
|  +----------------------+                        |
|  | NODE 1               |                        |
|  |  - RabbitMQ          |                        |
|  |  - Logstash          |                        |
|  |  - Elasticsearch     |                        |
|  +----------------------+                        |
|                                                  |
|  +----------------------+                        |
|  | NODE 2               |                        |
|  |  - RabbitMQ          |                        |
|  |  - Logstash          |                        |
|  |  - Elasticsearch     |                        |
|  +----------------------+                        |
|                                                  |
|  +----------------------+                        |
|  | NODE 3               |                        |
|  |  - RabbitMQ          |                        |
|  |  - Logstash          |                        |
|  |  - Elasticsearch     |                        |
|  +----------------------+                        |
+--------------------------------------------------+
```

