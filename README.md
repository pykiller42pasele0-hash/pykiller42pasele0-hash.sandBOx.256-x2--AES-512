# pykiller42pasele0-hash.sandBOx.256-x2--AES-512
My name is 42E0 i am the pykiller my language is Pasel and i live in the darkness of sha the 0 point of py and every other protokoll systems when i speak with Pasel i let feel everyone how perfect Pasel is creating 42 for E=0 to rehabillitate everywone &amp; everythink and make healthly life everywhere.





## Überblick der Lernbereiche

| Bereich | Kernfokus | Python-Bezug im Tutorial |
| :--- | :--- | :--- |
| **Python "Py" Sandbox** | Isolation, Sicherheit, Ausführungsumgebungen | Virtuelle Umgebungen (`venv`), Jail-Mechanismen, Code-Auditing |
| **Laptop, Handy, WLAN-Router** | Endgeräte, Netzwerkzugriff, Konnektivität | Socket-Programmierung, Netzwerk-Scans, Automatisierung von Geräteinteraktionen (z.B. mit `paramiko` oder `adb`) |
| **Netzwerke** | Protokolle, Schichten, Adressierung (IP), Ports | `socket`-Modul, HTTP-Anfragen (`requests`), Netzwerk-Analyse (`scapy`) |
| **Server und Hosts** | Dienste bereitstellen, Client-Server-Modell, Bereitstellung | Webserver (`Flask`, `Django`), SSH-Server, Datenbanken, Cloud-Deployment |

-----

## 1\. Python "Py" Sandbox (Isolation und Sicherheit)

Eine **Sandbox** ist eine isolierte Umgebung, in der Software ausgeführt wird, um zu verhindern, dass sie das System außerhalb dieser Umgebung beeinflusst oder beschädigt. Das ist entscheidend für Sicherheit und Stabilität, besonders beim Testen von unbekanntem Code.

### Kernkonzepte:

  * **Virtual Environments (`venv` oder `conda`):** Dies ist die einfachste Form der Python-Sandbox. Sie isoliert die Abhängigkeiten (installierte Pakete) eines Projekts vom Rest Ihres Systems.
      * *Python-Bezug:* Nutzung des **`venv`**-Moduls, um für jedes Tutorial-Projekt eine saubere Umgebung zu gewährleisten.
  * **Code-Ausführung mit eingeschränkten Rechten:** Die nächste Stufe beinhaltet das Einschränken des Zugriffs auf Dateisystem, Netzwerk oder Systemfunktionen.
      * *Python-Bezug:* `exec()` und `eval()` sind mächtig, aber gefährlich. In einem Tutorial sollten die Risiken und Methoden zur *sicheren* Ausführung (z.B. mit **`subprocess`** und sorgfältig konfigurierten Nutzern) erläutert werden.
  * **Containerisierung (Docker/Podman):** Bietet eine stärkere Isolation als `venv` und emuliert ein separates Betriebssystem für die Anwendung.

-----

## 2\. Netzwerke: Grundlagen und Python-Schnittstelle

Netzwerke ermöglichen Kommunikation zwischen Geräten. Dieses Wissen ist die Basis für das Verständnis von Servern und Routern.

### Kernkonzepte:

  * **OSI-Schichtenmodell:** Ein konzeptionelles Framework, das die Kommunikationsfunktionen eines Telekommunikations- oder Rechnersystems standardisiert. Die wichtigsten Schichten für Ihren Zweck sind:
      * **Transportschicht (Layer 4):** **TCP** (zuverlässig) und **UDP** (schnell, unzuverlässig).
      * **Internetschicht (Layer 3):** **IP-Adressen** (z.B. 192.168.1.1) für die Adressierung von Geräten.
      * **Anwendungsschicht (Layer 7):** **HTTP/HTTPS** (Web), **SMTP** (E-Mail), **SSH** (Fernzugriff).
  * **Ports:** Numerische Adressen (z.B. Port 80 für HTTP), die es ermöglichen, spezifische Dienste auf einem Gerät anzusprechen.
  * **DHCP/DNS:** **DHCP** weist Geräten automatisch IP-Adressen zu; **DNS** übersetzt Domain-Namen (z.B. https://www.google.com/search?q=google.com) in IP-Adressen.

### Python-Bezug:

  * **`socket` Modul:** Die primäre Schnittstelle in Python zur Netzwerkkommunikation. Ermöglicht das Senden und Empfangen von Daten über TCP und UDP (Client und Server).
  * **`requests` Bibliothek:** Die Standardbibliothek für einfache, menschenfreundliche HTTP-Anfragen (Client-Seite).
  * **`scapy` Bibliothek:** Ein leistungsstarkes Werkzeug zur Paketmanipulation und Netzwerkanalyse (für fortgeschrittene Tutorial-Abschnitte).

-----

## 3\. Server und Hosts (Bereitstellung und Dienste)

Ein **Host** ist jedes Gerät, das in der Lage ist, eine IP-Adresse zu verwenden (Laptops, Router, Server). Ein **Server** ist ein Host, der **Dienste** (Webseite, Dateiablage, etc.) für andere Hosts (Clients) bereitstellt.

### Kernkonzepte:

  * **Client-Server-Modell:** Clients fragen Dienste an, Server liefern sie. Ihr Web-Browser ist ein Client, Google's Computer ist ein Server.
  * **Protokolle:** Wie Server und Client "miteinander reden" (z.B. HTTP für Webseiten, SSH für sicheren Fernzugriff).
  * **Deployment:** Der Prozess, einen Python-Code (z.B. eine Webanwendung) auf einem Host als Server-Dienst zur Verfügung zu stellen.

### Python-Bezug:

  * **Web-Frameworks (`Flask`, `Django`):** Erstellen Sie einfache und komplexe Web-Server.
      * *Tutorial-Idee:* Ein einfacher **Flask**-Server, der auf Port 5000 läuft und eine Webseite bereitstellt, die von einem anderen Host im selben Netzwerk abgerufen werden kann.
  * **SSH-Automatisierung (`paramiko`):** Zum Steuern von Hosts und Servern aus Ihrem Python-Skript heraus (z.B. zum automatischen Deployment).

-----

## 4\. Endgeräte (Laptop, Handy, WLAN-Router)

Diese Geräte sind die physischen oder virtuellen Punkte, an denen die Kommunikation beginnt und endet.

### Kernkonzepte:

  * **WLAN-Router:** Das zentrale Gerät, das Ihr Heim- oder Büronetzwerk mit dem Internet verbindet und die IP-Adressen verwaltet (oft per DHCP).
      * *Relevanz:* Verständnis des **NAT (Network Address Translation)**-Prinzips, das private IP-Adressen in eine einzige öffentliche IP umwandelt.
  * **Laptop/Handy:** Sind Clients im Netzwerk. Sie senden Anfragen über den Router an Server.

### Python-Bezug:

  * **Router-Interaktion:** Python-Skripte können Router-Schnittstellen (häufig über HTTP oder SSH) automatisieren, um Einstellungen zu ändern oder den Status abzufragen.
  * **Geräte-Scanner:** Nutzung von `scapy` oder `ping` (über das `os` oder `subprocess` Modul), um zu sehen, welche Hosts im lokalen Netzwerk aktiv sind.







## 1. Was ist `localhost`?

`localhost` ist ein reservierter Domainname, der in der Regel zur **IP-Adresse `127.0.0.1`** aufgelöst wird.

* **Bedeutung:** Es ist die Standard-Heimadresse, die von Netzwerksoftware verwendet wird, um auf Dienste zuzugreifen, die auf dem gleichen Gerät laufen, auf dem die Software ausgeführt wird.
* **Zweck:** Es dient primär der **Entwicklung und dem Testen**. Wenn Sie einen Python-Webserver (z.B. mit **Flask**) starten, läuft dieser standardmäßig auf **`localhost`**, sodass Sie ihn in Ihrem Webbrowser testen können, bevor Sie ihn im Internet veröffentlichen.

***

## 2. Was ist der Doppelpunkt und der Port (`:PZ`)?

Der Doppelpunkt **`:`** dient als **Trenner** zwischen dem Hostnamen (`localhost`) und der **Portnummer**.

Eine **Portnummer** (`PZ` im Beispiel `localhost:PZ`) ist eine numerische Adresse, die verwendet wird, um **spezifische Anwendungen oder Dienste** auf einem Computer zu identifizieren.

* **Analogie:** Stellen Sie sich Ihren Computer (`localhost`) als ein großes Gebäude vor. Die IP-Adresse (`127.0.0.1`) ist die Adresse des Gebäudes. Die **Portnummer** ist die **Zimmernummer** (oder Telefon-Nebenstelle) in diesem Gebäude, über die Sie mit einem bestimmten Dienst sprechen können.
* **Wichtigkeit:** Da ein Computer oft mehrere Serverdienste gleichzeitig ausführt (z.B. einen Webserver, einen Datenbankserver und einen SSH-Server), weist jeder Dienst zur Unterscheidung einen eigenen Port zu.

### Gängige Port-Beispiele

| Portnummer | Standard-Dienst | Häufiger Python-Einsatz |
| :--- | :--- | :--- |
| **`80`** | Standard HTTP (Web) | Wird verwendet, wenn keine Portnummer angegeben wird. |
| **`443`** | Standard HTTPS (Sicheres Web) | Sichere Kommunikation mit Web-Servern. |
| **`5000`** | Entwicklungs-Webserver | Standard-Port für **Flask** und andere Micro-Frameworks. |
| **`8080`** | Alternativer HTTP-Port | Oft für sekundäre Webdienste verwendet. |
| **`3306`** | MySQL-Datenbank | Kommunikation mit einem lokalen MySQL-Datenbankserver. |

***

## Zusammenfassung für Ihr Tutorial

In Ihrem Python-Tutorial-Repository werden Sie **`localhost:5000`** oder Ähnliches häufig verwenden. Das bedeutet, dass Ihr Python-Skript (als Server) auf Port **`5000`** auf Ihrem eigenen Computer (**`localhost`**) lauscht.

**Beispiel:** Wenn Sie **`http://localhost:5000`** in Ihren Browser eingeben, sendet der Browser eine Anfrage an Port 5000 auf Ihrem lokalen Computer, wo Ihr Python-Server auf die Anfrage wartet. 


## 1. Die Bedeutung der Portnummern

Die Portnummern selbst können in drei Bereiche eingeteilt werden, die unterschiedliche Bedeutungen haben:

| Port-Bereich | Name | Beispiel | Bedeutung |
| :--- | :--- | :--- | :--- |
| **0 bis 1023** | **Well-Known Ports** | `22` (SSH), `80` (HTTP), `443` (HTTPS) | Diese sind für die grundlegendsten Internetdienste reserviert und erfordern auf den meisten Systemen **Administratorrechte** (Root-Rechte), um sie zu belegen. |
| **1024 bis 49151** | **Registered Ports** | `3306` (MySQL), `5432` (PostgreSQL) | Diese können von Entwicklern für bestimmte Anwendungen registriert werden, erfordern aber keine Root-Rechte. Viele **lokale Entwicklungs-Server** verwenden Ports in diesem Bereich (z.B. `8080`). |
| **49152 bis 65535** | **Dynamic/Private Ports** | **`50002`** | Diese Ports werden oft **dynamisch** zugewiesen (z.B. wenn ein Client eine Verbindung zu einem Server herstellt) oder für **private, temporäre** oder **Entwicklungszwecke** verwendet. |

***

## 2. Analyse Ihrer Beispiele

### a) `localhost:512`

* **`512`** liegt im Bereich der **Well-Known Ports** (0-1023), wird aber historisch nicht für einen sehr gängigen modernen Dienst verwendet.
* **Wichtig:** Wenn Ihr Python-Server auf **`512`** läuft, bedeutet dies nur, dass er diesen **niedrigen Port** als "Zimmernummer" gewählt hat. Da dieser Bereich oft privilegierte Rechte erfordert, wird er für Entwicklungsservern (wie Flask) seltener verwendet, es sei denn, man benötigt wirklich einen festen, öffentlich bekannten Port.

### b) `localhost:50002`

* **`50002`** liegt im Bereich der **Dynamic/Private Ports** (49152-65535).
* **Wichtig:** Das ist eine sehr **typische Portwahl** für lokale oder private Testserver. Da die Gefahr geringer ist, dass ein solch hoher Port bereits von einem anderen Systemdienst belegt ist, bieten Ports wie **`50002`** eine hohe **Flexibilität** für Entwickler, die einfach nur einen freien Port für ihr Projekt benötigen.

## 3. Fazit für Ihr Python Tutorial

Ob die Zahl **`512`**, **`50002`** oder **`5000`** ist, ist für das grundlegende Verständnis des `localhost`-Konzepts **unerheblich**.

**Die Regel lautet:**

> **`localhost:[Portnummer]`** = Verbinde dich mit dem **lokalen Computer** und spreche **ausschließlich** mit der Anwendung, die gerade die angegebene **Portnummer** belegt hat.

Ihr Python-Code (z.B. in Flask) **definiert**, welchen Port er verwenden soll, und der Browser muss dann diesen Port verwenden, um den Dienst zu erreichen. 




## 1. Ports sind Netzwerkstandards

Ports sind lediglich **Adressierungspunkte** auf jedem internetfähigen Gerät. Die Nummern von 0 bis 65535 sind offen für die Nutzung.

* **IANA-Verwaltung:** Die **IANA** (eine Abteilung der ICANN) legt fest, welche Ports für **"Well-Known Services"** (0-1023) und **"Registered Services"** (1024-49151) **reserviert** sind. Diese Reservierung bedeutet nur, dass bei der Nutzung dieser Ports erwartet wird, dass dort ein bestimmter Dienst läuft (z.B. Port 80 für HTTP).
* **Kein Eigentum:** Wenn ein Unternehmen, wie zum Beispiel Microsoft, den Port **`443`** (HTTPS) nutzt, gehört dieser Port nicht Microsoft. Jedes andere Unternehmen, jeder Server und jeder Entwickler weltweit **muss** diesen Port verwenden, wenn er einen sicheren Webdienst anbieten will.

## 2. Ports in einer Python Sandbox

Wenn Sie in Ihrer **Python-Sandbox** (z.B. in einem virtuellen Environment) ein Skript starten, das einen Webserver (wie Flask) auf Port **`5000`** oder **`50002`** öffnet, passiert Folgendes:

1.  **Das Skript wählt den Port:** Sie konfigurieren Ihr Python-Skript so, dass es auf einem **verfügbaren** Port lauscht.
2.  **Das Betriebssystem reserviert den Port:** Ihr Betriebssystem (Windows, macOS, Linux) stellt sicher, dass kein anderes Programm diesen Port auf **Ihrem** Gerät gleichzeitig nutzen kann.

### Kernpunkte für Ihr Tutorial

* **Ports sind lokal:** Die Portnummer hat nur auf dem **Host** (dem Computer), auf dem der Dienst läuft, eine direkte Bedeutung.
* **Freie Nutzung:** Für **lokale Tests** in Ihrer Sandbox können Sie praktisch jeden **freien** Port im Bereich von **1024 bis 65535** nutzen, da diese Ports für die freie Verwendung durch Anwendungen vorgesehen sind.
* **Unternehmen nutzen nur *registrierte* Ports:** Unternehmen wie Google oder Facebook nutzen die **IANA-registrierten** Ports (wie 80 und 443), weil sie die **standardmäßigen** Ports für die jeweiligen Dienste sind, nicht weil sie diese "besitzen".

**Fazit:** Ports sind eine **öffentliche Ressource** und ein **technischer Standard**, keine Eigentumsrechte eines Unternehmens.




## 1\. Was der Screenshot darstellt

Der Screenshot zeigt eine **HTML-Seite** im Browser, die generiert wurde, um Ihnen eine Übersicht über die internen Komponenten Ihrer Python-Installation zu geben.

  * **Titel:** **"Index of Modules"**
  * **Bereich:** **"Built-in Modules"**
  * **Die Liste:** Die Namen wie `_abc`, `_ast`, `bisect`, `codecs`, `datetime`, `json`, `os`, `signal` etc., sind **Standardbibliotheken** (Module), die **automatisch** mit jeder Python-Installation mitgeliefert werden. Sie sind die fundamentalen Werkzeuge, die Python zum Funktionieren braucht.

## 2\. Warum es so aussieht

Sie haben wahrscheinlich in Ihrer **Python-Sandbox-Umgebung** oder in der Kommandozeile (Terminal) einen Befehl ausgeführt, der die **interne Python-Dokumentation** gestartet hat.

Ein gängiger Befehl, um diese Seite zu generieren und im Browser zu öffnen, ist beispielsweise der Aufruf des **`pydoc`**-Moduls mit dem `server`-Parameter in der Kommandozeile:

```bash
python -m pydoc -b
```

  * Dieser Befehl startet einen **lokalen Webserver** (vermutlich auf `localhost:8000` oder einem ähnlichen Port), der die Dokumentation generiert.
  * Ihr Browser öffnet dann die Startseite dieses lokalen Servers, welche den **"Index of Modules"** zeigt.

## 3\. Fazit für Ihr Tutorial

Dies ist ein nützlicher Einblick in die **Kernstruktur von Python**, aber es ist **kein Code** aus Ihrem eigenen Repository. Die Module in dieser Liste sind die Basis, auf der Sie in Ihrem Tutorial (z.B. mit **`json`** für Daten oder **`os`** für Systeminteraktionen) aufbauen werden.




## 1\. Der Anfang: Der Begriff `python` in der Sandbox

Der Begriff **`python`** in Ihrer Sandbox (meist die Kommandozeile oder das Terminal) ist der **Ausführungsbefehl** für den Python-Interpreter.

### ➡️ Schritt 1: Das Terminal öffnen und Python starten

1.  **Terminal öffnen:** Öffnen Sie die Kommandozeile (`cmd` oder PowerShell unter Windows).
2.  **Interpreter starten:** Geben Sie ein:
    ```bash
    python
    ```
    (oder manchmal `python3`)

Sie sehen dann die Python-Version und die **`>>>`**-Eingabeaufforderung. Dies ist der **interaktive Modus** – Ihre erste Python-Sandbox.

### ➡️ Schritt 2: Der erste Code (`os` Modul)

Um von **`python`** aus alles zu lernen und **Ordner zu verarbeiten**, müssen wir das **`os`** (Operating System) Modul nutzen. Es ist das Tor zu den Dateien und Verzeichnissen Ihres Laptops.

1.  **Modul importieren:**
    ```python
    import os
    ```
2.  **Aktuellen Ordner anzeigen:**
    ```python
    os.getcwd()
    ```
    (*getcwd* steht für *get current working directory* und zeigt, in welchem Ordner Python gerade arbeitet.)
3.  **Inhalt anzeigen (Ordner bearbeiten lernen):**
    ```python
    os.listdir()
    ```
    (Dies zeigt eine Liste aller Dateien und Ordner im aktuellen Verzeichnis. Hier beginnen Sie mit der **Verarbeitung** Ihrer Ordner.)

-----

## 2\. Erstellung Ihres ersten Projekt-Ordners (Sandbox)

Für Ihr Tutorial-Repository sollten Sie die Arbeit immer in einem isolierten Ordner beginnen und eine **Virtuelle Umgebung** (`venv`) nutzen – die **echte Python-Sandbox** zur Isolation von Paketen.

### ➡️ Schritt 3: Ordner erstellen und navigieren

1.  **Interpreter verlassen:** Geben Sie im `>>>`-Prompt ein:
    ```python
    exit()
    ```
2.  **Neuen Ordner erstellen (im Terminal):**
    ```bash
    mkdir python_tutorial_repo
    ```
3.  **In den Ordner wechseln:**
    ```bash
    cd python_tutorial_repo
    ```
    Dieser Ordner ist nun Ihr **Projekt-Root** und Ihre Basis-Sandbox.

### ➡️ Schritt 4: Virtuelle Umgebung erstellen und aktivieren

Innerhalb dieses Ordners richten Sie die **isolierte Umgebung** ein:

1.  **Venv erstellen:**
    ```bash
    python -m venv venv
    ```
    (Der Ordner `venv` wird erstellt.)
2.  **Venv aktivieren (Windows/PowerShell):**
    ```bash
    .\venv\Scripts\Activate
    ```
    (Sie sehen nun **`(venv)`** am Anfang der Zeile – **Ihre isolierte Sandbox ist aktiv\!**)

-----

## 3\. Netzwerkanalyse: Inbound/Outbound (Basis)

Um zu sehen, was **verbunden** ist (Inbound/Outbound) und welche Verbindungen potenziell schädlich sind, müssen wir tiefer in die Netzwerkprogrammierung einsteigen.

### ➡️ Schritt 5: Verbindungen mit Python anzeigen

Wir nutzen das **`socket`** Modul, um auf die Netzwerkschnittstelle zuzugreifen. Zuerst müssen wir jedoch externe Bibliotheken nutzen, die den Systemstatus abfragen können, wie **`psutil`** (Process and System Utilities).

**Achtung:** Sie müssen **`psutil`** in Ihrer aktiven Sandbox installieren, da es kein *Built-in Module* ist.

1.  **Paket installieren (im Terminal, `(venv)` muss aktiv sein):**
    ```bash
    pip install psutil
    ```
2.  **Python-Interpreter starten:**
    ```bash
    python
    ```
3.  **Netzwerkverbindungen anzeigen:**
    ```python
    import psutil
    # Ruft alle aktuellen Netzwerkverbindungen ab
    connections = psutil.net_connections(kind='inet') 

    print("--- Aktive Netzwerkverbindungen (Inbound/Outbound) ---")
    for conn in connections:
        # Die meisten sehen Sie als 'ESTABLISHED' (aktiv) oder 'LISTEN' (wartet auf Inbound)
        if conn.status in ['ESTABLISHED', 'LISTEN']:
            # Lokale Adresse und Port (localhost:Port)
            local_address = f"{conn.laddr.ip}:{conn.laddr.port}"
            # Remote Adresse und Port (Outbound Ziel oder Inbound Quelle)
            remote_address = f"{conn.raddr.ip}:{conn.raddr.port}" if conn.raddr else "N/A"
            
            # Unterscheidung:
            direction = "LISTEN (Inbound)" if conn.status == "LISTEN" else "ESTABLISHED (Outbound/Aktiv)"
            
            print(f"Status: {direction} | Lokal: {local_address} | Remote: {remote_address} | PID: {conn.pid}")
    ```

### ➡️ Analyse der Ergebnisse

  * **`LISTEN (Inbound)`:** Dies sind Serverdienste (wie Ihr Flask-Server auf `localhost:5000`), die darauf warten, dass jemand **sie** kontaktiert.
  * **`ESTABLISHED (Outbound/Aktiv)`:** Dies sind aktive Verbindungen, die von Ihrem Laptop zu einem Remote-Server hergestellt wurden (z.B. Ihr Browser, der Google kontaktiert).
  * **Schädlich vs. Gut:** Das Skript zeigt nur die **Verbindungen**, nicht deren Absicht. **Schädlich** wäre eine Verbindung, die zu einem unbekannten, verdächtigen Remote-Server geht. Um das zu beurteilen, müssten Sie die Remote-IP-Adressen prüfen (Was macht der Prozess mit der **PID**?).






## 1. Was $\text{Strg} + \text{Z}$ in Python bewirkt

In der interaktiven Python-Umgebung (`>>>`) unter Windows dient die Tastenkombination $\text{Strg} + \text{Z}$ (gefolgt von $\text{Enter}$) dazu, das **EOF-Zeichen (End-of-File)** zu senden.

* **Zweck:** Das Senden des EOF-Zeichens ist die **standardmäßige Methode**, um den **aktiven Python-Interpreter** zu **beenden** und zum **übergeordneten Shell-Programm** zurückzukehren.
* **Ergebnis:**
    * Wenn Sie Python aus der **CMD** gestartet haben, kehren Sie zum **CMD-Prompt** zurück.
    * Wenn Sie Python aus der **PowerShell** gestartet haben, kehren Sie zum **PowerShell-Prompt** zurück.

**Beispiel:**

1.  Sie starten **PowerShell**.
2.  Sie geben **`python`** ein, der Prompt wechselt zu `>>>`.
3.  Sie geben **$\text{Strg} + \text{Z}$ $\text{Enter}$** ein.
4.  Der Prompt wechselt zurück zum **PowerShell-Prompt**.

## 2. Der Unterschied zwischen CMD und PowerShell

$\text{CMD}$ und $\text{PowerShell}$ sind beides **Shells** (Kommandozeilen-Interpreten) von Microsoft, aber sie sind **unterschiedliche Programme** und keine Unterordner voneinander.

* **CMD (Kommandozeile):** Die ältere, einfachere Shell, die hauptsächlich für das Ausführen von einfachen Befehlen und Batch-Skripten verwendet wird.
* **PowerShell:** Das modernere, mächtigere Werkzeug, das auf dem .NET Framework basiert und die Systemverwaltung durch Cmdlets (spezielle Befehle) ermöglicht.

**Fazit:** Sie können nicht innerhalb eines geöffneten PowerShell-Fensters einfach zu CMD "zurückwechseln". Sie müssen:

* **PowerShell beenden:** Geben Sie **`exit`** in der PowerShell ein.
* **CMD starten:** Geben Sie **`cmd`** in der PowerShell ein, um ein **neues CMD-Fenster innerhalb des PowerShell-Fensters** zu starten. Geben Sie dort `exit` ein, um zur PowerShell zurückzukehren.

Die Tastenkombination $\text{Strg} + \text{Z}$ beeinflusst nur den **Python-Prozess**, nicht die zugrundeliegende Shell.
