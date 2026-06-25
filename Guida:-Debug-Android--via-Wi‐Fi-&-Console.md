# Guida: Debug Android via Wi-Fi & Console

Questa guida illustra come configurare un dispositivo mobile per eseguire il debug di applicazioni Android utilizzando esclusivamente la connessione Wi-Fi e i comandi da terminale (ADB e Gradle), senza l'utilizzo di Android Studio.

---

## 1. Preparazione del Dispositivo 
Prima di iniziare, è necessario abilitare le funzionalità di sviluppo sul telefono.

1.  **Attivare Opzioni Sviluppatore:**
    *   Vai in **Impostazioni** > **Informazioni sul telefono**.
    *   Tocca **Numero build** 7 volte velocemente finché non appare il messaggio "Ora sei uno sviluppatore".
2.  **Abilitare Debug USB:**
    *   Torna in **Impostazioni** > **Sistema** > **Opzioni per gli sviluppatori**.
    *   Attiva la voce **Debug USB**.

---

## 2. Connessione Wireless (Wi-Fi)
Per connettere il telefono al pc senza cavi, entrambi i dispositivi devono essere sulla stessa rete Wi-Fi.

### Metodo A: Pairing Moderno (Consigliato)
1.  Collega temporaneamente il dispositivo al pc tramite cavo USB per la prima autorizzazione.
2.  Apri il terminale e digita: `adb_pair` (se non riconosciuto, usa il metodo B).
3.  Sul telefono apparirà un codice QR o un codice numerico. Accettalo sul terminale inserendo i dati richiesti.
4.  Una volta accoppiato, scollega il cavo.

### Metodo B: Connessione Diretta (Legacy)
1.  Collega il telefono via USB e digita: `adb tcpip 5555`.
2.  Scollega il cavo.
3.  Trova l'indirizzo IP del tuo Pixel nelle impostazioni Wi-Fi del telefono.
4.  Connettiti tramite terminale:
    ```bash
    adb connect [INDIRIZZO_IP_DEL_TELEFONO]:5555
    ```

**Verifica della connessione:**
Esegui il comando seguente per assicurarti che il dispositivo sia visibile:
```bash
adb devices
```
Dovrebbe apparire come: 192.168.x.x:5555_device

## 3. Gestione delle Build con Gradle
Utilizza i comandi Gradle per compilare e installare l'app direttamente nel tuo flusso di lavoro senza dover aprire Android Studio.

| Comando | Descrizione | Utilizzo ideale |
| :--- | :--- | :--- |
| **`./gradlew installDebug`** | Compila il codice, genera l'APK e lo installa automaticamente sul Pixel. | **Sviluppo quotidiano.** Consigliato per testare modifiche istantanee. |
| **`./gradlew assembleDebug`** | Compila il codice e genera l'APK, ma **non** la installa sul dispositivo. | Quando devi generare un file da inviare a terzi o per build di CI/CD. |
| **`./gradlew clean`** | Pulisce le cartelle di build precedenti. | Utile se riscontri errori persistenti dopo modifiche alla configurazione. |

## 4. Monitoraggio e Debug (Logcat)
Poiché non utilizzi Android Studio, il comando `logcat` è il tuo strumento principale per vedere cosa accade all'interno dell'app durante l'esecuzione.

### Comandi base di Log:
*   **Visualizzare tutto il log in tempo reale:**
    ```bash
    adb logcat
    ```
*   **Pulire la schermata dei log prima di un test:**
    ```bash
    adb logcat -c
    ```

### Filtrare i log (Essenziale per lo sviluppo):
Il sistema Android genera migliaia di messaggi al secondo. Per vedere solo quelli rilevanti alla tua app, usa i filtri:

*   **Filtrare per livello di gravità (Errori e Warning):**
    ```bash
    adb logcat *:E
    ```
*   **Filtrare per Tag specifico:**
    Se nel codice hai definito dei tag (es. "MyAuthModule"), puoi isolare solo quelli:
    ```bash
    adb logcat -s MyAuthModule
    ```
*   **Filtrare tramite stringa (grep):**
    Utile se vuoi vedere tutto ciò che contiene il nome del tuo pacchetto o una parola chiave specifica:
    ```bash
    adb logcat | grep "com.tuo.pacchetto"
    ```
## 5. Intent e Comandi Avanzati
Utilizza questi comandi per interagire con specifiche funzionalità dell'app o testare intent complessi tramite terminale.

*   **Eseguire un Intent specifico (es. aprire un file con protocollo custom):**
    ```bash
    adb shell am start -W -a android.intent.action.VIEW -d "ed2k://|file|test_file_esempio.txt|1024|31D6CFE0D16AE931B73C59D7E0C089C0|/" com.chim.amuleremotegui
    ```
    *(Nota: Questo comando avvia l'attività specifica indicata dal pacchetto `com.chim.amuleremotegui` passando i parametri del file ed2k).*
## 6. Riassunto Comandi Rapidi (Cheat Sheet)

| Azione | Comando |
| :--- | :--- |
| **Verifica connessione** | `adb devices` |
| **Installa app (compilando)** | `./gradlew installDebug` |
| **Installa manualmente** | `adb install -r nome_app.apk` |
| **Riavvia un'attività** | `adb shell am start -n com.package.name/.ActivityName` |
| **Forza chiusura app** | `adb shell am force-stop com.package.name` |
| **Log filtrati per errore** | `adb logcat *:E` |

## 7. Risoluzione Problemi (Troubleshooting)

*   **Dispositivo non trovato:** Verifica che il Wi-Fi sia attivo e che entrambi i dispositivi siano sulla stessa rete. Riprova `adb connect [IP]`.
*   **Permesso negato:** Controlla sullo schermo del Pixel se appare una richiesta di autorizzazione per il debug USB e clicca su "Consenti sempre".
*   **Errore di permessi su gradlew:** Se ricevi "Permission denied", esegui `chmod +x gradlew` nella cartella del progetto.
*   **Connessione instabile:** Se la connessione Wi-Fi cade spesso, prova a usare una banda 2.4GHz più stabile o controlla che il router non abbia filtri per i dispositivi multipli.
*   **Versione incompatibile:** Se si vuole installare una versione da play store, ma e' presente sul dispositivo una versione debug, eseguire il comando:  adb uninstall com.chim.amuleremotegui
