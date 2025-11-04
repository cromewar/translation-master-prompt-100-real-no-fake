---
title: "Tu Primera Transacción"
description: "Crea y envía tu primera transacción en la blockchain de Aptos: transfiere monedas entre cuentas con ejemplos en TypeScript y Python."
sidebar:
  label: "Tu Primera Transacción"
---

import { Aside, Steps, TabItem, Tabs } from '@astrojs/starlight/components';

Las transacciones son la forma fundamental de cambiar datos en la blockchain de Aptos. Piensa en ellas como si enviaras un paquete: necesitas especificar qué estás enviando, a quién va dirigido y luego rastrearlo hasta que se confirme la entrega. En términos de blockchain, las transacciones te permiten transferir monedas, llamar a funciones de smart contracts y actualizar el estado on-chain.

Este tutorial te guiará para crear y enviar tu primera transacción en la blockchain de Aptos. Aprenderás a:

1.  Configurar tu entorno de desarrollo
2.  Crear cuentas de prueba y fondearlas
3.  Construir una transacción para transferir monedas
4.  Simular la transacción para estimar costos
5.  Firmar y enviar la transacción
6.  Verificar que la transacción se ejecutó correctamente

<Aside type="note">
  Este tutorial se basa en conceptos de la blockchain de Aptos. Si eres nuevo en el desarrollo blockchain, no te preocupes, explicaremos los conceptos clave sobre la marcha.

  Puedes saltar al [ejemplo de código completo](#full-code-sample) o seguir leyendo para ver una guía paso a paso.
</Aside>

## 1. Configurando tu Entorno

<Tabs>
  <TabItem label="TypeScript">
    Antes de que podamos crear transacciones, necesitamos configurar nuestro entorno de desarrollo con las herramientas y SDKs necesarios.

    <Steps>
      1. Instala el SDK de TypeScript

         Instala el SDK de TypeScript usando tu gestor de paquetes preferido:

         <Tabs>
           <TabItem label="npm">
             ```shellscript filename="Terminal"
             npm install @aptos-labs/ts-sdk
             ```
           </TabItem>

           <TabItem label="yarn">
             ```shellscript filename="Terminal"
             yarn add @aptos-labs/ts-sdk
             ```
           </TabItem>

           <TabItem label="pnpm">
             ```shellscript filename="Terminal"
             pnpm add @aptos-labs/ts-sdk
             ```
           </TabItem>
         </Tabs>

      2. Crea un directorio para el proyecto

         Crea un nuevo directorio para tu proyecto:

         ```shellscript filename="Terminal"
         mkdir mi-primera-transaccion
         cd mi-primera-transaccion
         ```

      3. Crea un nuevo archivo

         Crea un nuevo archivo llamado `transaction.ts`:

         <Tabs>
           <TabItem label="Mac/Linux">
             ```shellscript filename="Terminal"
             touch transaction.ts
             ```
           </TabItem>

           <TabItem label="Windows">
             ```shellscript filename="Terminal"
             type nul > transaction.ts
             ```
           </TabItem>
         </Tabs>
    </Steps>
  </TabItem>

  <TabItem label="Python">
    Antes de que podamos crear transacciones, necesitamos configurar nuestro entorno de desarrollo con las herramientas y SDKs necesarios.

    <Steps>
      1. Instala el SDK de Python

         Instala el SDK de Python usando pip:

         ```shellscript filename="Terminal"
         pip install aptos-sdk
         ```

      2. Crea un directorio para el proyecto

         Crea un nuevo directorio para tu proyecto:

         ```shellscript filename="Terminal"
         mkdir mi-primera-transaccion
         cd mi-primera-transaccion
         ```

      3. Crea un nuevo archivo

         Crea un nuevo archivo llamado `transaction.py`:

         <Tabs>
           <TabItem label="Mac/Linux">
             ```shellscript filename="Terminal"
             touch transaction.py
             ```
           </TabItem>

           <TabItem label="Windows">
             ```shellscript filename="Terminal"
             type nul > transaction.py
             ```
           </TabItem>
         </Tabs>
    </Steps>
  </TabItem>
</Tabs>

## 2. Creando Cuentas de Prueba

<Tabs>
  <TabItem label="TypeScript">
    En la blockchain, todas las transacciones deben provenir de una cuenta. Vamos a crear dos cuentas de prueba: una para enviar monedas (Alice) y otra para recibirlas (Bob).

    <Steps>
      1. Configura el cliente

         Primero, necesitamos inicializar el cliente de Aptos que se conectará a la blockchain. Abre `transaction.ts` en tu editor y añade:

         ```typescript filename="transaction.ts"
         import {
           Account,
           Aptos,
           AptosConfig,
           Network,
         } from "@aptos-labs/ts-sdk";

         async function main() {
           // Inicializa el cliente de Aptos
           const config = new AptosConfig({ network: Network.DEVNET });
           const aptos = new Aptos(config);

           console.log("Conectado a la devnet de Aptos");

           // Más código irá aquí
         }

         main().catch(console.error);
         ```

         <Aside type="note">
           Nos estamos conectando a la **Devnet** de Aptos, que es una network de testing donde puedes experimentar sin usar monedas reales. La Devnet se reinicia periódicamente, así que no guardes nada importante allí. Puedes explorar el código fuente completo del SDK de TypeScript en el [repositorio aptos-ts-sdk](https://github.com/aptos-labs/aptos-ts-sdk).
         </Aside>

      2. Genera las cuentas

         Añade este código dentro de tu función `main()` para crear dos cuentas - Alice (emisora) y Bob (receptor):

         ```typescript filename="transaction.ts"
         // Genera dos cuentas
         const alice = Account.generate();
         const bob = Account.generate();

         console.log("=== Addresses ===");
         console.log(`Address de Alice: ${alice.accountAddress}`);
         console.log(`Address de Bob: ${bob.accountAddress}`);
         ```

         <Aside type="note">
           Cada cuenta tiene un "address" (dirección) único (como un número de cuenta bancaria) y un "keypair" (par de claves, como tus credenciales de inicio de sesión). El "address" se deriva de la clave pública, mientras que la clave privada se mantiene secreta y se usa para firmar transacciones. Para más detalles sobre cómo funcionan las cuentas en Aptos, mira [Conceptos básicos de Cuentas](/network/blockchain/accounts).
         </Aside>

      3. Fondea las cuentas

         Añade este código después de generar las cuentas para obtener monedas de prueba (test coins) del faucet:

         ```typescript filename="transaction.ts"
         // Fondea las cuentas con APT de prueba del faucet de la devnet
         console.log("\n=== Fondeando cuentas ===");
         await aptos.fundAccount({
           accountAddress: alice.accountAddress,
           amount: 100_000_000, // 1 APT = 100,000,000 octas
         });
         console.log("Cuentas fondeadas exitosamente");

         // Revisa los balances iniciales
         const aliceBalance = await aptos.getAccountAPTAmount({
           accountAddress: alice.accountAddress,
         });
         const bobBalance = await aptos.getAccountAPTAmount({
           accountAddress: bob.accountAddress,
         });

         console.log("\n=== Balances Iniciales ===");
         console.log(`Alice: ${aliceBalance} octas`);
         console.log(`Bob: ${bobBalance} octas`);
         ```

      4. Corre el código

         Probemos nuestro código hasta ahora:

         ```shellscript filename="Terminal"
         npx ts-node transaction.ts
         ```

         Deberías ver un output similar a este:

         ```
         Conectado a la devnet de Aptos
         === Addresses ===
         Address de Alice: 0x978c213990c4833df71548df7ce49d54c759d6b6d932de22b24d56060b7af2aa
         Address de Bob: 0x7af2d6c93a2feafc9b69b5e8ad9d6b513b260f62f23f3a384a3a2e4a84694a9b

         === Fondeando cuentas ===
         Cuentas fondeadas exitosamente

         === Balances Iniciales ===
         Alice: 100000000 octas
         Bob: 0 octas
         ```

         <Aside type="note">
           Los "addresses" que veas serán diferentes de los mostrados aquí, ya que se generan aleatoriamente cada vez.
         </Aside>
    </Steps>
  </TabItem>

  <TabItem label="Python">
    En la blockchain, todas las transacciones deben provenir de una cuenta. Vamos a crear dos cuentas de prueba: una para enviar monedas (Alice) y otra para recibirlas (Bob).

    <Steps>
      1. Configura el cliente

         Primero, necesitamos inicializar el cliente de Aptos que se conectará a la blockchain. Abre `transaction.py` en tu editor y añade:

         ```python filename="transaction.py"
         import asyncio
         from aptos_sdk.account import Account
         from aptos_sdk.async_client import FaucetClient, RestClient
         from aptos_sdk.transactions import EntryFunction, TransactionPayload, TransactionArgument, RawTransaction
         from aptos_sdk.bcs import Serializer
         import time

         # Configuración de la network
         NODE_URL = "[https://fullnode.devnet.aptoslabs.com/v1](https://fullnode.devnet.aptoslabs.com/v1)"
         FAUCET_URL = "[https://faucet.devnet.aptoslabs.com](https://faucet.devnet.aptoslabs.com)"

         async def main():
             # Inicializa los clientes
             rest_client = RestClient(NODE_URL)
             faucet_client = FaucetClient(FAUCET_URL, rest_client)

             print("Conectado a la devnet de Aptos")

             # Más código irá aquí

         if __name__ == "__main__":
             asyncio.run(main())
         ```

         <Aside type="note">
           Nos estamos conectando a la **Devnet** de Aptos, que es una network de testing donde puedes experimentar sin usar monedas reales. La Devnet se reinicia periódicamente, así que no guardes nada importante allí. Puedes explorar el código fuente completo del SDK de Python en el [repositorio aptos-python-sdk](https://github.com/aptos-labs/aptos-python-sdk).
         </Aside>

      2. Genera las cuentas

         Añade este código dentro de tu función `main()` para crear dos cuentas - Alice (emisora) y Bob (receptor):

         ```python filename="transaction.py"
         # Genera dos cuentas
         alice = Account.generate()
         bob = Account.generate()

         print("=== Addresses ===")
         print(f"Address de Alice: {alice.address()}")
         print(f"Address de Bob: {bob.address()}")
         ```

         <Aside type="note">
           Cada cuenta tiene un "address" (dirección) único (como un número de cuenta bancaria) y un "keypair" (par de claves, como tus credenciales de inicio de sesión). El "address" se deriva de la clave pública, mientras que la clave privada se mantiene secreta y se usa para firmar transacciones. Para más detalles sobre cómo funcionan las cuentas en Aptos, mira [Conceptos básicos de Cuentas](/network/blockchain/accounts).
         </Aside>

      3. Fondea las cuentas

         Añade este código después de generar las cuentas para obtener monedas de prueba (test coins) del faucet:

         ```python filename="transaction.py"
         # Fondea las cuentas con APT de prueba del faucet de la devnet
         print("\n=== Fondeando cuentas ===")
         alice_amount = 100_000_000  # 1 APT = 100,000,000 octas
         bob_amount = 0  # Bob empieza con 0 APT

         await faucet_client.fund_account(alice.address(), alice_amount)
         print("Cuenta fondeada exitosamente")

         # Revisa los balances iniciales
         alice_balance = await rest_client.account_balance(alice.address())
         bob_balance = await rest_client.account_balance(bob.address())

         print("\n=== Balances Iniciales ===")
         print(f"Alice: {alice_balance} octas")
         print(f"Bob: {bob_balance} octas")
         ```

      4. Corre el código

         Probemos nuestro código hasta ahora:

         ```shellscript filename="Terminal"
         python transaction.py
         ```

         Deberías ver un output similar a este:

         ```
         Conectado a la devnet de Aptos
         === Addresses ===
         Address de Alice: 0x978c213990c4833df71548df7ce49d54c759d6b6d932de22b24d56060b7af2aa
         Address de Bob: 0x7af2d6c93a2feafc9b69b5e8ad9d6b513b260f62f23f3a384a3a2e4a84694a9b

         === Fondeando cuentas ===
         Cuenta fondeada exitosamente

         === Balances Iniciales ===
         Alice: 100000000 octas
         Bob: 0 octas
         ```

         <Aside type="note">
           Los "addresses" que veas serán diferentes de los mostrados aquí, ya que se generan aleatoriamente cada vez.
         </Aside>
    </Steps>
  </TabItem>
</Tabs>

## 3. Construyendo una Transacción

<Tabs>
  <TabItem label="TypeScript">
    Ahora que tenemos cuentas fondeadas, creemos una transacción para transferir monedas de Alice a Bob. Esto es como rellenar un formulario especificando qué quieres enviar y a quién.

    <Steps>
      1. Entiende la estructura de la transacción

         Una transacción en Aptos tiene varios componentes clave:

         1.  **Emisor (Sender)**: La cuenta que inicia la transacción (Alice)
         2.  **Función**: La función on-chain a llamar (en este caso, una transferencia de monedas)
         3.  **Argumentos**: Datos necesarios para la función (address del receptor y cantidad)
         4.  **Parámetros de Gas**: Cantidad máxima de gas y precio unitario del gas
         5.  **Tiempo de Expiración**: Cuándo la transacción deja de ser válida si no se ejecuta
         6.  **Número de Secuencia**: Un contador que previene "replay attacks" (ataques de repetición)

         <Aside type="note">
           Todos los datos en las transacciones de Aptos se serializan usando **Binary Canonical Serialization (BCS)**, un formato compacto y determinista diseñado para el uso en blockchain. El SDK maneja esta serialización por ti.

           BCS asegura que los datos de la transacción se codifiquen de manera consistente en diferentes plataformas y lenguajes, lo cual es crítico para una blockchain donde la misma transacción podría ser procesada por nodos corriendo diferentes implementaciones.
         </Aside>

      2. Construye la transacción

         Añadamos código para construir una transacción que transfiera 1000 octas de Alice a Bob:

         Añade este código a tu función `main()`:

         ```typescript filename="transaction.ts"
         // 1. Construye la transacción
         console.log("\n=== 1. Construyendo la transacción ===");
         const transaction = await aptos.transaction.build.simple({
           sender: alice.accountAddress,
           data: {
             function: "0x1::aptos_account::transfer",
             functionArguments: [bob.accountAddress, 1000], // Transfiere 1000 octas
           },
         });
         console.log("Transacción construida exitosamente");

         // Accede a los detalles de la transacción desde la raw transaction
         const rawTxn = transaction.rawTransaction;
         console.log(`Emisor: ${rawTxn.sender}`);
         console.log(`Número de Secuencia: ${rawTxn.sequence_number}`);
         console.log(`Cantidad Máx. de Gas: ${rawTxn.max_gas_amount}`);
         console.log(`Precio Unitario del Gas: ${rawTxn.gas_unit_price}`);
         console.log(`Timestamp de Expiración: ${new Date(Number(rawTxn.expiration_timestamp_secs) * 1000).toISOString()}`);
         ```

         <Aside type="note">
           La función `0x1::aptos_account::transfer` es una función nativa (built-in) en el framework de Aptos que transfiere monedas entre cuentas. El prefijo `0x1` indica que es parte del framework principal. Tras bastidores, esta función llama al [código fuente del módulo Coin de Move](https://github.com/aptos-labs/aptos-core/blob/main/aptos-move/framework/aptos-framework/sources/coin.move) para realizar la transferencia real.
         </Aside>
    </Steps>
  </TabItem>

  <TabItem label="Python">
    Ahora que tenemos cuentas fondeadas, creemos una transacción para transferir monedas de Alice a Bob. Esto es como rellenar un formulario especificando qué quieres enviar y a quién.

    <Steps>
      1. Entiende la estructura de la transacción

         Una transacción en Aptos tiene varios componentes clave:

         1.  **Emisor (Sender)**: La cuenta que inicia la transacción (Alice)
         2.  **Función**: La función on-chain a llamar (en este caso, una transferencia de monedas)
         3.  **Argumentos**: Datos necesarios para la función (address del receptor y cantidad)
         4.  **Parámetros de Gas**: Cantidad máxima de gas y precio unitario del gas
         5.  **Tiempo de Expiración**: Cuándo la transacción deja de ser válida si no se ejecuta
         6.  **Número de Secuencia**: Un contador que previene "replay attacks" (ataques de repetición)

         <Aside type="note">
           Todos los datos en las transacciones de Aptos se serializan usando **Binary Canonical Serialization (BCS)**, un formato compacto y determinista diseñado para el uso en blockchain. El SDK maneja esta serialización por ti.

           BCS asegura que los datos de la transacción se codifiquen de manera consistente en diferentes plataformas y lenguajes, lo cual es crítico para una blockchain donde la misma transacción podría ser procesada por nodos corriendo diferentes implementaciones.
         </Aside>

      2. Construye la transacción

         Añade el siguiente código a tu función `main()` para construir una transacción que transfiera 1000 octas de Alice a Bob:

         ```python filename="transaction.py"
         # 1. Construye la transacción
         print("\n=== 1. Construyendo la transacción ===")

         # Crea el payload de la entry function
         # Esto especifica qué función llamar y con qué argumentos
         entry_function = EntryFunction.natural(
             "0x1::aptos_account",  # Address y nombre del módulo
             "transfer",            # Nombre de la función
             [],                    # Argumentos de tipo (vacío para esta función)
             [
                 # Argumentos de la función con su tipo de serialización
                 TransactionArgument(bob.address(), Serializer.struct),  # Address del receptor
                 TransactionArgument(1000, Serializer.u64),              # Cantidad a transferir (1000 octas)
             ],
         )

         # Obtén el chain ID para la transacción
         chain_id = await rest_client.chain_id()

         # Obtén el número de secuencia actual del emisor
         account_data = await rest_client.account(alice.address())
         sequence_number = int(account_data["sequence_number"])

         # Crea la raw transaction (transacción en crudo) con todos los campos requeridos
         raw_transaction = RawTransaction(
             sender=alice.address(),                                    # Address del emisor
             sequence_number=sequence_number,                           # Número de secuencia para prevenir replay attacks
             payload=TransactionPayload(entry_function),                # La función a llamar
             max_gas_amount=2000,                                       # Máximas unidades de gas a usar
             gas_unit_price=100,                                        # Precio por unidad de gas en octas
             expiration_timestamps_secs=int(time.time()) + 600,         # Expira en 10 minutos
             chain_id=chain_id,                                         # Chain ID para asegurar la network correcta
         )

         print("Transacción construida exitosamente")
         print(f"Emisor: {raw_transaction.sender}")
         print(f"Número de Secuencia: {raw_transaction.sequence_number}")
         print(f"Cantidad Máx. de Gas: {raw_transaction.max_gas_amount}")
         print(f"Precio Unitario del Gas: {raw_transaction.gas_unit_price}")
         print(f"Timestamp de Expiración: {time.ctime(raw_transaction.expiration_timestamps_secs)}")
         ```

         <Aside type="note">
           La función `0x1::aptos_account::transfer` es una función nativa (built-in) en el framework de Aptos que transfiere monedas entre cuentas. El prefijo `0x1` indica que es parte del framework principal. Tras bastidores, esta función llama al [código fuente del módulo Coin de Move](https://github.com/aptos-labs/aptos-core/blob/main/aptos-move/framework/aptos-framework/sources/coin.move) para realizar la transferencia real.

           El SDK de Python usa varios componentes clave para construir transacciones:

           - `EntryFunction.natural()` crea una referencia a una función de Move llamable
           - `TransactionArgument` con tipos de `Serializer` asegura la serialización BCS correcta
           - `TransactionPayload` envuelve la entry function para incluirla en la transacción
           - `RawTransaction` combina todos los parámetros en una transacción completa

           Este enfoque por capas te da un control detallado sobre la construcción de la transacción.
         </Aside>
    </Steps>
  </TabItem>
</Tabs>

## 4. Simulando la Transacción

<Tabs>
  <TabItem label="TypeScript">
    Antes de enviar una transacción, es prudente simularla primero para estimar el costo de gas. Es como comprobar los costos de envío antes de mandar un paquete.

    <Steps>
      1. Simula la transacción

         Añade este código después de construir la transacción:

         ```typescript filename="transaction.ts"
         // 2. Simula la transacción
         console.log("\n=== 2. Simulando la transacción ===");
         const [simulationResult] = await aptos.transaction.simulate.simple({
           signerPublicKey: alice.publicKey,
           transaction,
         });

         const gasUsed = parseInt(simulationResult.gas_used);
         const gasUnitPrice = parseInt(simulationResult.gas_unit_price);
         console.log(`Unidades de gas estimadas: ${gasUsed}`);
         console.log(`Costo de gas estimado: ${gasUsed * gasUnitPrice} octas`);
         console.log(`La transacción ${simulationResult.success ? "tendría éxito" : "fallaría"}`);
         ```

         <Aside type="note">
           El **gas** es la comisión (fee) computacional que se paga para procesar transacciones en la blockchain. El costo total se calcula como `gas_used × gas_unit_price`. Durante la simulación, la blockchain ejecuta la transacción en un entorno temporal para estimar estos costos sin hacer cambios permanentes en el estado de la blockchain. Esto te ayuda a evitar transacciones fallidas por gas insuficiente.
         </Aside>
    </Steps>
  </TabItem>

  <TabItem label="Python">
    Antes de enviar una transacción, es prudente simularla primero para estimar el costo de gas. Es como comprobar los costos de envío antes de mandar un paquete.

    <Steps>
      1. Simula la transacción

         Añade este código después de construir la transacción:

         ```python filename="transaction.py"
         # 2. Simula la transacción
         print("\n=== 2. Simulando la transacción ===")

         # Crea una transacción BCS para simulación
         # Esto no envía realmente la transacción a la blockchain
         simulation_transaction = await rest_client.create_bcs_transaction(alice, TransactionPayload(entry_function))

         # Simula la transacción para estimar costos de gas y revisar errores
         simulation_result = await rest_client.simulate_transaction(simulation_transaction, alice)

         # Extrae y muestra los resultados de la simulación
         gas_used = int(simulation_result[0]['gas_used'])
         gas_unit_price = int(simulation_result[0]['gas_unit_price'])
         success = simulation_result[0]['success']

         print(f"Unidades de gas estimadas: {gas_used}")
         print(f"Costo de gas estimado: {gas_used * gas_unit_price} octas")
         print(f"La transacción {'tendría éxito' if success else 'fallaría'}")
         ```

         <Aside type="note">
           El **gas** es la comisión (fee) computacional que se paga para procesar transacciones en la blockchain. El costo total se calcula como `gas_used × gas_unit_price`. Durante la simulación, la blockchain ejecuta la transacción en un entorno temporal para estimar estos costos sin hacer cambios permanentes en el estado de la blockchain. Esto te ayuda a evitar transacciones fallidas por gas insuficiente.
         </Aside>
    </Steps>
  </TabItem>
</Tabs>

## 5. Firmando y Enviando la Transacción

<Tabs>
  <TabItem label="TypeScript">
    Ahora que hemos construido y simulado la transacción, necesitamos firmarla con la clave privada de Alice y enviarla a la blockchain.

    <Steps>
      1. Firma la transacción

         La firma prueba que Alice autorizó esta transacción:

         Añade este código después de simular la transacción:

         ```typescript filename="transaction.ts"
         // 3. Firma la transacción
         console.log("\n=== 3. Firmando la transacción ===");
         const senderAuthenticator = aptos.transaction.sign({
           signer: alice,
           transaction,
         });
         console.log("Transacción firmada exitosamente");
         ```

         <Aside type="note">
           Las **firmas digitales** funcionan como un sello o firma personal en el mundo físico. Prueban que la transacción fue autorizada por el propietario de la cuenta (quien tiene la clave privada) y que no ha sido manipulada.
         </Aside>

      2. Envía la transacción

         Añade este código después de firmar la transacción para enviar la transacción firmada a la blockchain:

         ```typescript filename="transaction.ts"
         // 4. Envía la transacción
         console.log("\n=== 4. Enviando la transacción ===");
         const pendingTransaction = await aptos.transaction.submit.simple({
           transaction,
           senderAuthenticator,
         });
         console.log(`Transacción enviada con hash: ${pendingTransaction.hash}`);
         ```

         <Aside type="note">
           El **hash de la transacción** es un identificador único para tu transacción, similar a un número de seguimiento para un paquete. Al enviar una transacción, la blockchain de Aptos realiza varias validaciones, incluyendo la verificación de la firma y asegurar que el número de secuencia no se haya usado antes (previniendo "replay attacks"). Puedes usar el hash para revisar el estado de tu transacción en el [Aptos Explorer](https://explorer.aptoslabs.com/) o mediante la [API REST](/build/apis/fullnode-rest-api).
         </Aside>
    </Steps>
  </TabItem>

  <TabItem label="Python">
    Ahora que hemos construido y simulado la transacción, necesitamos firmarla con la clave privada de Alice y enviarla a la blockchain.

    <Steps>
      1. Firma la transacción

         La firma prueba que Alice autorizó esta transacción:

         Añade este código después de simular la transacción:

         ```python filename="transaction.py"
         # 3. Firma la transacción
         print("\n=== 3. Firmando la transacción ===")

         # Firma la raw transaction con la clave privada del emisor
         # Esto crea una firma criptográfica que prueba que el emisor autorizó esta transacción
         signed_transaction = await rest_client.create_bcs_signed_transaction(
             alice,                           # Cuenta con la clave privada
             TransactionPayload(entry_function),  # El payload de nuestra transacción
             sequence_number=sequence_number  # Usa el mismo número de secuencia que antes
         )

         print("Transacción firmada exitosamente")
         # No podemos extraer fácilmente la firma del objeto de transacción firmado,
         # pero podemos confirmar que fue creado
         ```

         <Aside type="note">
           Las **firmas digitales** funcionan como un sello o firma personal en el mundo físico. Prueban que la transacción fue autorizada por el propietario de la cuenta (quien tiene la clave privada) y que no ha sido manipulada.
         </Aside>

      2. Envía la transacción

         Añade este código después de firmar la transacción para enviar la transacción firmada a la blockchain:

         ```python filename="transaction.py"
         # 4. Envía la transacción
         print("\n=== 4. Enviando la transacción ===")

         # Envía la transacción firmada a la blockchain
         # Esto transmite (broadcast) la transacción a la network para su procesamiento
         tx_hash = await rest_client.submit_bcs_transaction(signed_transaction)

         print(f"Transacción enviada con hash: {tx_hash}")
         ```

         <Aside type="note">
           El **hash de la transacción** es un identificador único para tu transacción, similar a un número de seguimiento para un paquete. Al enviar una transacción, la blockchain de Aptos realiza varias validaciones, incluyendo la verificación de la firma y asegurar que el número de secuencia no se haya usado antes (previniendo "replay attacks"). Puedes usar el hash para revisar el estado de tu transacción en el [Aptos Explorer](https://explorer.aptoslabs.com/) o mediante la [API REST](/build/apis/fullnode-rest-api).
         </Aside>
    </Steps>
  </TabItem>
</Tabs>

## 6. Esperando la Confirmación

<Tabs>
  <TabItem label="TypeScript">
    Después de enviar una transacción, necesitamos esperar a que sea procesada por la blockchain. Esto es como esperar a que un paquete sea entregado.

    <Steps>
      1. Espera a que se complete la transacción

         Añade este código después de enviar la transacción:

         ```typescript filename="transaction.ts"
         // 5. Espera a que la transacción se complete
         console.log("\n=== 5. Esperando que la transacción se complete ===");
         const txnResult = await aptos.waitForTransaction({
           transactionHash: pendingTransaction.hash,
         });
         console.log(`Transacción completada con estado: ${txnResult.success ? "SUCCESS" : "FAILURE"}`);

         // Si quieres ver más detalles sobre la transacción:
         console.log(`VM Status: ${txnResult.vm_status}`);
         console.log(`Gas usado: ${txnResult.gas_used}`);
         ```

      2. Verifica los resultados

         Añade este código después de esperar la transacción para revisar los balances y confirmar que la transferencia funcionó:

         ```typescript filename="transaction.ts"
         // Revisa los balances finales
         const aliceFinalBalance = await aptos.getAccountAPTAmount({
           accountAddress: alice.accountAddress,
         });
         const bobFinalBalance = await aptos.getAccountAPTAmount({
           accountAddress: bob.accountAddress,
         });

         console.log("\n=== Balances Finales ===");
         console.log(`Alice: ${aliceFinalBalance} octas (gastó ${aliceBalance - aliceFinalBalance} octas en transferencia y gas)`);
         console.log(`Bob: ${bobFinalBalance} octas (recibió 1000 octas)`);
         ```

      3. Corre el código completo

         ```shellscript filename="Terminal"
         npx ts-node transaction.ts
         ```

         Deberías ver un output similar a este:

         ```
         Conectado a la devnet de Aptos
         === Addresses ===
         Address de Alice: 0x978c213990c4833df71548df7ce49d54c759d6b6d932de22b24d56060b7af2aa
         Address de Bob: 0x7af2d6c93a2feafc9b69b5e8ad9d6b513b260f62f23f3a384a3a2e4a84694a9b

         === Fondeando cuentas ===
         Cuentas fondeadas exitosamente

         === Balances Iniciales ===
         Alice: 100000000 octas
         Bob: 0 octas

         === 1. Construyendo la transacción ===
         Transacción construida exitosamente
         Emisor: 0x978c213990c4833df71548df7ce49d54c759d6b6d932de22b24d56060b7af2aa
         Número de Secuencia: 0
         Cantidad Máx. de Gas: 20000
         Precio Unitario del Gas: 100
         Timestamp de Expiración: 2025-03-05T22:59:21.000Z

         === 2. Simulando la transacción ===
         Unidades de gas estimadas: 146
         Costo de gas estimado: 14600 octas
         La transacción tendría éxito

         === 3. Firmando la transacción ===
         Transacción firmada exitosamente

         === 4. Enviando la transacción ===
         Transacción enviada con hash: 0x3a8a3e34a1c64ad9d7636a3a827b7ec3bb12d73825b36fa06d425c5a3b42cccc

         === 5. Esperando que la transacción se complete ===
         Transacción completada con estado: SUCCESS
         VM Status: Executed successfully
         Gas usado: 146

         === Balances Finales ===
         Alice: 99984400 octas (gastó 15600 octas en transferencia y gas)
         Bob: 1000 octas (recibió 1000 octas)
         ```

         <Aside type="note">
           Nota que el balance de Alice disminuyó en más de 1000 octas. La cantidad extra es el "gas fee" (comisión de gas) pagado para procesar la transacción. Tras bastidores, al revisar los balances, el SDK consulta el recurso `CoinStore` para el `AptosCoin` (`0x1::coin::CoinStore<0x1::aptos_coin::AptosCoin>`) y lee el valor almacenado actual. Esto demuestra cómo el SDK abstrae interacciones complejas de la blockchain en simples llamadas a funciones.
         </Aside>
    </Steps>
  </TabItem>

  <TabItem label="Python">
    Después de enviar una transacción, necesitamos esperar a que sea procesada por la blockchain. Esto es como esperar a que un paquete sea entregado.

    <Steps>
      1. Espera a que se complete la transacción

         Añade este código después de enviar la transacción:

         ```python filename="transaction.py"
         # 5. Espera a que la transacción se complete
         print("\n=== 5. Esperando que la transacción se complete ===")

         # Espera a que la transacción sea procesada por la blockchain
         # Esto sondea (polls) la blockchain hasta que la transacción es confirmada
         await rest_client.wait_for_transaction(tx_hash)

         # Obtén los detalles de la transacción para revisar su estado
         transaction_details = await rest_client.transaction_by_hash(tx_hash)
         success = transaction_details["success"]
         vm_status = transaction_details["vm_status"]
         gas_used = transaction_details["gas_used"]

         print(f"Transacción completada con estado: {'SUCCESS' if success else 'FAILURE'}")
         print(f"VM Status: {vm_status}")
         print(f"Gas usado: {gas_used}")
         ```

      2. Verifica los resultados

         Añade este código después de esperar la transacción para revisar los balances y confirmar que la transferencia funcionó:

         ```python filename="transaction.py"
         # Revisa los balances finales
         alice_final_balance = await rest_client.account_balance(alice.address())
         bob_final_balance = await rest_client.account_balance(bob.address())

         print("\n=== Balances Finales ===")
         print(f"Alice: {alice_final_balance} octas (gastó {alice_balance - alice_final_balance} octas en transferencia y gas)")
         print(f"Bob: {bob_final_balance} octas (recibió 1000 octas)")
         ```

      3. Corre el código completo

         ```shellscript filename="Terminal"
         python transaction.py
         ```

         Deberías ver un output similar a este:

         ```
         Conectado a la devnet de Aptos
         === Addresses ===
         Address de Alice: 0x978c213990c4833df71548df7ce49d54c759d6b6d932de22b24d56060b7af2aa
         Address de Bob: 0x7af2d6c93a2feafc9b69b5e8ad9d6b513b260f62f23f3a384a3a2e4a84694a9b

         === Fondeando cuentas ===
         Cuenta fondeada exitosamente

         === Balances Iniciales ===
         Alice: 100000000 octas
         Bob: 0 octas

         === 1. Construyendo la transacción ===
         Transacción construida exitosamente
         Emisor: 0x978c213990c4833df71548df7ce49d54c759d6b6d932de22b24d56060b7af2aa
         Número de Secuencia: 0
         Cantidad Máx. de Gas: 2000
         Precio Unitario del Gas: 100
         Timestamp de Expiración: Wed Mar 05 22:59:21 2025

         === 2. Simulando la transacción ===
         Unidades de gas estimadas: 146
         Costo de gas estimado: 14600 octas
         La transacción tendría éxito

         === 3. Firmando la transacción ===
         Transacción firmada exitosamente

         === 4. Enviando la transacción ===
         Transacción enviada con hash: 0x3a8a3e34a1c64ad9d7636a3a827b7ec3bb12d73825b36fa06d425c5a3b42cccc

         === 5. Esperando que la transacción se complete ===
         Transacción completada con estado: SUCCESS
         VM Status: Executed successfully
         Gas usado: 146

         === Balances Finales ===
         Alice: 99984400 octas (gastó 15600 octas en transferencia y gas)
         Bob: 1000 octas (recibió 1000 octas)
         ```

         <Aside type="note">
           Nota que el balance de Alice disminuyó en más de 1000 octas. La cantidad extra es el "gas fee" (comisión de gas) pagado para procesar la transacción. Tras bastidores, al revisar los balances, el SDK consulta el recurso `CoinStore` para el `AptosCoin` (`0x1::coin::CoinStore<0x1::aptos_coin::AptosCoin>`) y lee el valor almacenado actual.
         </Aside>
    </Steps>
  </TabItem>
</Tabs>

## 7. (Opcional) Explora tu Transacción On-Chain

Ahora que has ejecutado una transacción exitosamente, puedes explorarla en el Aptos Explorer. Esto te ayudará a entender cómo se registran las transacciones en la blockchain y qué información está disponible públicamente.

<Steps>
  1. Copia el hash de tu transacción

     Desde el output de tu terminal, copia el hash de la transacción que se imprimió después de enviarla. Se ve algo así:

     ```
     Transacción enviada con hash: 0x3a8a3e34a1c64ad9d7636a3a827b7ec3bb12d73825b36fa06d425c5a3b42cccc
     ```

  2. Abre el Aptos Explorer

     Ve al [Aptos Explorer](https://explorer.aptoslabs.com/?network=devnet).

  3. Asegúrate de estar en la network Devnet

     Busca "Devnet" en la esquina superior derecha, o cambia de network haciendo clic en el menú desplegable y seleccionando Devnet.

     ![Cambiando a la network Devnet en el Aptos Explorer](~/images/screenshots/explorer_devnet.png)

  4. Busca tu transacción

     Pega el hash de tu transacción en la barra de búsqueda en el centro de la página.

     <Aside type="caution">
       ¡No presiones Enter! Hay un bug conocido donde la búsqueda con Enter no funciona.
     </Aside>

  5. Mira los detalles de la transacción

     Espera a que aparezcan los resultados, luego haz clic en el hash de la transacción para ver sus detalles.

     Deberías ver información sobre tu transacción, incluyendo:

     - Estado (debería ser "Success")
     - Timestamp (marca de tiempo)
     - Gas usado
     - Addresses del emisor y receptor
     - Cantidad transferida

  6. Explora más

     Desde la página de detalles de la transacción, puedes:

     - Hacer clic en los "addresses" del emisor o receptor para ver los detalles de sus cuentas
     - Ver los cambios exactos hechos al estado de la blockchain
     - Ver el payload y los argumentos de la transacción

     <Aside type="note">
       El Explorador es una herramienta poderosa para **debuggear** transacciones y entender la actividad de la blockchain. Los desarrolladores lo usan frecuentemente para verificar que sus transacciones se ejecutaron como esperaban y para investigar cualquier problema.
     </Aside>
</Steps>

## 8. Siguientes Pasos

¡Felicidades! Has creado y ejecutado exitosamente tu primera transacción en la blockchain de Aptos. Aquí hay algunas sugerencias de qué explorar a continuación:

**Aprende sobre transacciones más complejas**:

- [Firmas de Múltiples Agentes](/build/sdks/ts-sdk/building-transactions/multi-agent-transactions) - Transacciones que requieren múltiples firmantes
- [Patrocinio de Transacciones](/build/sdks/ts-sdk/building-transactions/sponsoring-transactions) - Hacer que otra cuenta pague los "gas fees"
- [Transacciones en Lote](/build/sdks/ts-sdk/building-transactions/batching-transactions) - Enviar múltiples transacciones eficientemente

<Aside type="note">
  Los enlaces anteriores son para el SDK de Typescript, pero los principios son los mismos si estás usando Python o Rust.
</Aside>

**Explora smart contracts o los conceptos básicos de las cuentas**:

- [Tu Primer Módulo de Move](/build/guides/first-move-module) - Crea tu propio smart contract
- [Conceptos Básicos de Cuentas](/network/blockchain/accounts)

¡[Únete al Discord de Aptos](https://discord.gg/aptoslabs) y comparte lo que estás construyendo!

## Ejemplo de Código Completo

Los ejemplos de código completos a continuación combinan todos los fragmentos que hemos cubierto en este tutorial:

<Tabs>
  <TabItem label="TypeScript">
    ```typescript filename="transaction.ts"
    import { Account, Aptos, AptosConfig, Network } from "@aptos-labs/ts-sdk";

    async function main() {
      // Inicializa el cliente de Aptos
      const config = new AptosConfig({ network: Network.DEVNET });
      const aptos = new Aptos(config);

      console.log("Conectado a la devnet de Aptos");

      // Más código irá aquí
      // Genera dos cuentas
      const alice = Account.generate();
      const bob = Account.generate();

      console.log("=== Addresses ===");
      console.log(`Address de Alice: ${alice.accountAddress}`);
      console.log(`Address de Bob: ${bob.accountAddress}`);

      // Fondea las cuentas con APT de prueba del faucet de la devnet
      console.log("\n=== Fondeando cuentas ===");
      await aptos.fundAccount({
        accountAddress: alice.accountAddress,
        amount: 100_000_000, // 1 APT = 100,000,000 octas
      });
      await aptos.fundAccount({
        accountAddress: bob.accountAddress,
        amount: 0, // Bob empieza con 0 APT
      });
      console.log("Cuentas fondeadas exitosamente");

      // Revisa los balances iniciales
      const aliceBalance = await aptos.getAccountAPTAmount({
        accountAddress: alice.accountAddress,
      });
      const bobBalance = await aptos.getAccountAPTAmount({
        accountAddress: bob.accountAddress,
      });

      console.log("\n=== Balances Iniciales ===");
      console.log(`Alice: ${aliceBalance} octas`);
      console.log(`Bob: ${bobBalance} octas`);

      // 1. Construye la transacción
      console.log("\n=== 1. Construyendo la transacción ===");
      const transaction = await aptos.transaction.build.simple({
        sender: alice.accountAddress,
        data: {
          function: "0x1::aptos_account::transfer",
          functionArguments: [bob.accountAddress, 1000], // Transfiere 1000 octas
        },