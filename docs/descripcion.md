# Descripción del proyecto

Texto para el campo "Describe your project" del formulario de entrega.

---

**Nodus desanuda las deudas entre negocios.**

## El problema

En Chile un negocio puede cerrar teniendo plata por cobrar. La ley da 30 días para pagar una factura, pero el promedio real es de 44, y cuando una pyme le paga a otra pyme llega a 53. Muchas veces el atraso viene en cadena: quien te debe también está esperando que le paguen. Seis de cada diez pymes dicen estar al borde del cierre o endeudadas por estos atrasos.

Y muchas de esas deudas forman círculos: la panadería le debe 100 al molino, el molino le debe 80 al transportista y el transportista le debe 90 a la panadería. Los tres tienen plata por cobrar y ninguno tiene suficiente para pagar.

## La solución

Nodus encuentra esos círculos, cancela todas las deudas a la vez y mueve solo la diferencia. En el ejemplo hay dos formas de hacerlo:

- **Liquidar todo:** se cancelan los 270 moviendo solo 20. La panadería y el transportista pagan 10 cada uno y el molino recibe 20.
- **Sin mover dinero:** se descuentan 80 de cada deuda. Se cancelan 240 con cero pesos movidos y quedan 30 por pagar.

En los dos casos nadie queda mejor ni peor que antes: lo que cada negocio deja de cobrar es igual a lo que deja de deber más lo que recibe.

## Cómo funciona

1. **Registrar.** El acreedor registra lo que le deben y el deudor lo acepta con su firma.
2. **Detectar.** Un buscador fuera de cadena encuentra los círculos cada vez que cambian las deudas. No es de confianza: el contrato valida todo de nuevo.
3. **Firmar.** Cada negocio ve solo su parte (cuánto deja de deber, cuánto dejan de deberle y cuánto paga neto) y firma solo lo suyo con su passkey.
4. **Liquidar.** Con la última firma, una sola transacción cancela todas las deudas del círculo y paga los netos. Si falta una firma, no pasa nada.

## Por qué Stellar

Compensar deudas no es nuevo, pero siempre hay alguien en el medio: una cámara de compensación, o un factoring que compra la factura a entre 1 % y 2,2 % mensual. En Stellar lo que hay en el medio es un contrato de código abierto que no se queda con nada.

- **Contrato Soroban (Rust)** con el registro de deudas y la liquidación. `settle` calcula el neto de cada parte, exige la autorización de todas (`require_auth`) y mueve los netos. Todas las firmas viajan en una misma transacción atómica: o pasa todo, o no pasa nada.
- **Smart accounts de OpenZeppelin con passkey.** Cada negocio firma desde su dispositivo, sin frases semilla ni extensiones. Se puede agregar una passkey de respaldo y la de un contador, limitada por una policy propia (`contracts/allowlist`) a registrar y aceptar deudas, sin poder liquidar ni mover dinero.
- **Comisiones patrocinadas con OpenZeppelin Relayer (Channels).** Ningún negocio necesita XLM.
- **Pagos netos por Stellar Asset Contract** y los eventos del contrato como recibo público.
- **El servidor no es de confianza ni tiene custodia.** Guarda las firmas, corre el buscador y envía la liquidación, pero no puede alterar lo firmado: el navegador comprueba que lo que firma es exactamente el círculo en pantalla, y el contrato valida todo de nuevo.

## Qué está funcionando

Contrato, policy, buscador de círculos, indexador y aplicación web, en la red de pruebas de Stellar.

- **Aplicación:** https://nodus-stellar.vercel.app
- **Contrato:** [`CBHNJMALT3D44LRI6UD2AYECTTRPUVB6MF4EYYPVGBOJ2JC54UUNQJ7U`](https://stellar.expert/explorer/testnet/contract/CBHNJMALT3D44LRI6UD2AYECTTRPUVB6MF4EYYPVGBOJ2JC54UUNQJ7U)
- **20 negocios en una sola transacción,** con 20 firmas WebAuthn hechas por un script con llaves de prueba por software y verificadas en la cadena por las cuentas de passkey. Usó el 33 % del cómputo y el 44 % del tamaño que la red permite por transacción, medido el 3 de octubre de 2026 con los límites del protocolo 29 y sin medir el tamaño de los eventos. [Ver transacción](https://stellar.expert/explorer/testnet/tx/da968b3a8e5ec4a1008d67e5f6ef1bc9df330bf922fbb0e58862245558039b63)
- **3 negocios sin mover dinero,** liquidado por la API de la aplicación y el relayer, que pagó la comisión. Lo recorrió un script contra una instancia local de la app, con llaves de prueba por software. [Ver transacción](https://stellar.expert/explorer/testnet/tx/a2f068a9bf2dbdf736ddabf5860edcce487f0bf3230af49e246881f819558fdd)
- **Pruebas** del contrato, del buscador, del indexador, de las firmas y de la interfaz, más pruebas de punta a punta contra testnet. En CI corren el formato, el lint, los tipos, las pruebas que no usan la red, el build de la aplicación y el build y las pruebas de los contratos; las de punta a punta contra testnet se corren a mano.

## Qué está simulado y límites

- Corre solo en testnet y nada está auditado. El token de liquidación es un activo de prueba, no USDC real.
- Las deudas las declaran las partes: no hay conexión con las facturas del SII. La identidad de los negocios no se verifica.
- La compensación en cadena no tiene por sí sola efecto legal ni contable.
- Quién le debe a quién y cuánto queda público en la cadena.
- La aplicación propone círculos de hasta 8 negocios; el de 20 se armó con un script.
- **Sobre la demo del video:** los negocios (la panadería, el molino, el transportista y sus vecinos) son cuentas de prueba creadas por scripts. La aplicación pide cada firma con WebAuthn, como siempre, y en la grabación la responde el autenticador virtual del navegador, por eso no se ve el diálogo del sistema. Las transacciones son reales, en la red de pruebas.

## Próximos pasos

- Tomar las deudas desde las facturas electrónicas del SII en vez de declararlas a mano, y verificar la identidad de cada negocio.
- Auditoría y paso a mainnet con USDC. Lo que hay que revisar antes está en `docs/seguridad.md`.
- Privacidad de los montos y de quién le debe a quién.
- Círculos más grandes desde la aplicación, no solo por script.

## Enlaces

- **Video:** https://www.youtube.com/watch?v=HY0Obkx1N60
- **Repositorio:** https://github.com/mansep12/nodus (MIT)
- **Aplicación:** https://nodus-stellar.vercel.app
- **Arquitectura y modelo de confianza:** `docs/arquitectura.md` y `docs/seguridad.md` en el repositorio

## Fuentes de las cifras

- 30 días: plazo legal de pago de facturas en Chile.
- 44 días: Ranking de Pagadores de la Bolsa de Productos, julio 2025 a junio 2026 (Ex-Ante, 21 de agosto de 2026).
- 53 días entre pymes: Radiografía Pyme 2025 de Xepelin.
- 6 de cada 10: encuesta Asech y CobranzaOnline, julio–agosto 2025 (Diario Financiero, 23 de septiembre de 2025).
- Factoring entre 1 % y 2,2 % mensual: Pauta, julio 2026.

---

## English summary

Para pegar al final de la descripción: el video va en español, con subtítulos en inglés.

**Nodus unties the debts between businesses.** Small businesses owe each other money in circles: the bakery owes the mill 100, the mill owes the carrier 80, the carrier owes the bakery 90. Everyone is waiting to be paid before they can pay. Nodus finds those circles, cancels every debt at once and moves only the net: 270 of debt cleared by moving 20, or 240 cleared without moving any money.

Each business signs only its own part with a passkey, and a single atomic Soroban transaction cancels all the debts and pays the nets. If one signature is missing, nothing happens. There is no trusted operator and no custody: the server stores the signatures, runs the circle finder and submits the settlement, but it cannot alter what was signed, and an open-source contract that keeps nothing checks everything again. Built with a Soroban contract (Rust), OpenZeppelin smart accounts with passkeys, a custom policy for limited keys, fees sponsored through OpenZeppelin Relayer, and net payments through the Stellar Asset Contract.

Working on testnet: contract, circle finder, indexer and web app. A circle of 20 businesses was settled in one transaction with 20 WebAuthn signatures, made by a script with software test keys and verified on chain by the passkey accounts. It used 33 % of the compute and 44 % of the size the network allows per transaction, measured on 3 October 2026 against protocol 29 limits, without measuring event size. Simulated: invoices, business identity and the legal effect of the netting; the settlement token is a test asset; nothing is audited. In the video demo the businesses are test accounts driven by scripts and the passkey prompts are answered by the browser's virtual authenticator; the transactions are real testnet transactions.
