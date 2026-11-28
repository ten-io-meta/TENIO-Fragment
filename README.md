# 🧱 TENIO-Fragment

Este repositorio conserva una implementación histórica de TEN.IO que explora NFT con ETH asociado y redención mediante quema. No es el contrato UMBRAL actualmente configurado en la aplicación ni la referencia estricta del ERC-8060.

## 📄 Contrato histórico en Ethereum Mainnet

- **Dirección:** [`0x7c88fabe05fd373d56a728f9896f87ede10db789`](https://etherscan.io/address/0x7c88fabe05fd373d56a728f9896f87ede10db789)
- **Desplegador confirmado:** `0x75DA787FDA32092079dbe113c5c9DBC22CBBC455`
- **Transacción de creación:** [`0xc430e85d40ec0123cc3f819f42a3b27c274a43ba43e7f8c0975aeaa1de7047a1`](https://etherscan.io/tx/0xc430e85d40ec0123cc3f819f42a3b27c274a43ba43e7f8c0975aeaa1de7047a1)
- **Bloque de creación:** [22797015](https://etherscan.io/block/22797015)
- **Fecha de creación:** 2025-06-27 16:38:11 UTC
- **Red:** Ethereum Mainnet (chain ID 1)
- **Licencia declarada en la fuente principal:** MIT

### Corrección documental — 28 de noviembre de 2026

El README anterior indicaba el 28 de junio de 2025. Dos proveedores RPC independientes (dRPC y BlockPI) confirmaron el recibo de creación correcto, su bloque, fecha y desplegador. El [README anterior](https://github.com/ten-io-meta/TENIO-Fragment/blob/da98ea7c9e08ecbc2f870fa83579b2929b0ac27b/README.md) se conserva en el historial de Git.

English summary: the verified creation receipt dates this address to June 27, 2025, 16:38:11 UTC. It is a historical experiment, distinct from the active UMBRAL contract and the later ERC-8060 Draft.

[Consultar evidencia RPC reproducible](https://github.com/ten-io-meta/tenio-frontend-nuevo/actions/runs/46148770286/job/140990500380).

### Alcance y advertencia técnica

El [Solidity histórico conservado en este repositorio](https://github.com/ten-io-meta/TENIO-Fragment/blob/da98ea7c9e08ecbc2f870fa83579b2929b0ac27b/contracts/TENIOFragment.sol) muestra un precio de emisión de 0,12 ETH y un intento de reembolso de 0,10 ETH al quemar. Su función `withdraw()` permite al propietario administrativo retirar el saldo íntegro. Además, `burn()` destruye el NFT antes de comprobar si el saldo es suficiente; si es inferior a 0,10 ETH, esa fuente permite completar la quema sin reembolso.

Son observaciones de la fuente local, no una demostración de que el bytecode de esta dirección sea idéntico a esa fuente ni de que haya ocurrido pérdida de fondos. La correspondencia fuente/bytecode, el propietario actual y la solvencia de este contrato histórico requieren comprobación independiente. No utilizar como referencia de seguridad ni enviar fondos a partir de esta documentación. La quema del NFT no es reversible; recuperar ETH y restaurar el NFT son operaciones distintas.

## Continuidad del diseño económico de TEN.IO

Según la planificación actual del autor, UMBRAL es la excepción introductoria: su emisión histórica máxima es de 1.000 NFT, con 0,012 ETH de precio de emisión y 0,01 ETH de reembolso definido por el contrato al quemar correctamente. La referencia original de 0,12 ETH de emisión y 0,10 ETH de valor recuperable sigue siendo el punto de partida previsto para las colecciones posteriores. Algunas podrían incorporar un respaldo superior; sus importes concretos, condiciones y contratos todavía no están definidos.

La continuidad del modelo económico no supone reutilizar esta implementación histórica ni sus permisos de retirada. Cada nueva colección requerirá sus propias condiciones publicadas, comprobaciones de reservas, pruebas de ejecución y revisión antes de desplegarse. No es una oferta, una garantía de liquidez ni una promesa de rendimiento. ERC-8060 no prescribe estos importes.

## 📦 Fragmento oficial: Crack in the Silence

### 🎨 Metadata JSON

`ipfs://bafkreibzoqabzibuwjln6zhw5fab2s3skhm42sg5qqdeefiqopwpvut2ge`

[Ver JSON en Pinata Gateway](https://gateway.pinata.cloud/ipfs/bafkreibzoqabzibuwjln6zhw5fab2s3skhm42sg5qqdeefiqopwpvut2ge)

### 💽 ZIP asociado al registro creativo

Según el registro histórico del autor, el campo `zip` del JSON contiene un archivo con `audio.wav`, `letra.txt` y `readme.txt`. Es una referencia documental de la obra; no se afirma aquí que su contenido haya sido revalidado ni que IPFS por sí solo constituya prueba legal concluyente de autoría.

## 🌐 Versión histórica de pruebas

- **Dirección Sepolia documentada originalmente:** [`0xD360714b72796dC812A0c177B9Be45022D1f3f5B`](https://sepolia.etherscan.io/address/0xD360714b72796dC812A0c177B9Be45022D1f3f5B) — no revalidada en esta corrección.
- **Aplicación TEN.IO:** [https://ten-io-fragments.vercel.app/](https://ten-io-fragments.vercel.app/). Utiliza una configuración de contratos distinta.

## 🔁 Relación con TEN.IO y ERC-8060

- [TENIO-Origin](https://github.com/ten-io-meta/TENIO-Origin) documenta otro antecedente histórico del proyecto.
- [ERC-8060 — Draft oficial](https://eips.ethereum.org/EIPS/eip-8060) fue creado el 26 de octubre de 2025 por TEN.IO Meta.
- [Referencia de investigación ERC-8060](https://github.com/ten-io-meta/erc8060-native-eth-value) estudia una implementación posterior y separada.

Esta cronología no acredita prioridad mundial, conformidad con el ERC actual, ni una derivación directa de código entre los dos contratos históricos.

## ✍️ Propósito

TEN.IO explora música, arte y tecnología Ethereum. No farming. No promises.
Just fragments of truth.
**TEN.IO — The network never forgets.**
