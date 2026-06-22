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
