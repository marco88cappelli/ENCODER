# ENCODER

Libreria Arduino per la gestione di un encoder rotativo incrementale (es. KY-040) tramite 3 pin: **CLK** (incremento), **DT** (decremento) e **SW** (pulsante).

> **Compatibilità: solo AVR** (Arduino Uno, Nano, Mega, Leonardo, Micro, ecc.). La libreria è scritta volutamente per l'architettura AVR e non è pensata per essere portata su altre piattaforme (ESP32, SAMD, RP2040...).

## Come funziona

Alla rotazione (oraria o antioraria) o alla pressione del pulsante, la libreria esegue una funzione fornita dall'utente sotto forma di puntatore a funzione, con la seguente firma:

```cpp
typedef void(*funzione)();
```

Le funzioni gestite sono quindi 3:
1. **Incremento** — eseguita alla rotazione in senso orario
2. **Decremento** — eseguita alla rotazione in senso antiorario
3. **Pulsante** — eseguita alla pressione dello switch dell'encoder

La lettura dei pin avviene per polling (nessun interrupt): su sketch molto grandi o cicli `loop()` lenti è possibile perdere qualche passo di rotazione.

## Installazione

1. Scarica questa repository come ZIP (`Code` → `Download ZIP`).
2. Nell'IDE Arduino: `Sketch` → `Includi libreria` → `Aggiungi libreria da file .ZIP...` e seleziona il file scaricato.
3. In alternativa, copia la cartella `ENCODER` dentro la cartella `libraries` del tuo sketchbook Arduino (di solito `Documenti/Arduino/libraries`).

## API

```cpp
void begin(int PIN_INCREMENTO, int PIN_DECREMENTO, int PIN_PULSANTE,
           funzione funIn, funzione funDec, funzione funPull = NULL,
           bool pullUpI = true, bool pullUpD = true, bool pullUpP = true,
           bool inversione = true);

void controll_Encoder();
void controll_Button();
```

### `begin(...)`

Da chiamare una volta in `setup()` per inizializzare l'oggetto:

| Parametro | Descrizione | Default |
|---|---|---|
| `PIN_INCREMENTO` | Pin CLK dell'encoder | — |
| `PIN_DECREMENTO` | Pin DT dell'encoder | — |
| `PIN_PULSANTE` | Pin SW dell'encoder | — |
| `funIn` | Funzione eseguita alla rotazione oraria | — |
| `funDec` | Funzione eseguita alla rotazione antioraria | — |
| `funPull` | Funzione eseguita alla pressione del pulsante | `NULL` |
| `pullUpI` | `true` se il pin CLK usa la resistenza di pull-up interna | `true` |
| `pullUpD` | `true` se il pin DT usa la resistenza di pull-up interna | `true` |
| `pullUpP` | `true` se il pin SW usa la resistenza di pull-up interna | `true` |
| `inversione` | Inverte la logica di rilevamento del fronte (utile se il verso di rotazione risulta scambiato) | `true` |

### `controll_Encoder()`

Da chiamare ad ogni ciclo di `loop()`: intercetta la rotazione e invoca `funIn`/`funDec`.

### `controll_Button()`

Da chiamare ad ogni ciclo di `loop()`: intercetta la pressione del pulsante e invoca `funPull` (se impostata).

## Esempio

Vedi [`examples/EncoderControll/EncoderControll.ino`](examples/EncoderControll/EncoderControll.ino):

```cpp
#include <ENCODER.h>

#define CLK 2
#define DT  3
#define SW  4

MY_ENCODER enc;
int n;

void aumenta()     { n++; }
void diminuisci()  { n--; }
void pulsante()    { Serial.println("PULSANTE PREMUTO"); }

void setup() {
  Serial.begin(9600);
  enc.begin(CLK, DT, SW, aumenta, diminuisci, pulsante);
}

void loop() {
  enc.controll_Encoder();
  enc.controll_Button();
}
```

## Licenza

Distribuita con licenza [MIT](LICENSE).
