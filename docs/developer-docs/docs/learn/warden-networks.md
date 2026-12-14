---
sidebar_position: 5
description: "Warden Chain reference: chain IDs and endpoints for Mainnet and the Barra testnet. WARD has since moved to Base, BNB Chain and Robinhood Chain."
---

# Warden networks

:::tip
Warden Token Terminal finds, checks and trades tokens on Solana, Base, BNB Chain, Robinhood Chain and Arc: [wardenprotocol.org/token-terminal](https://wardenprotocol.org/token-terminal). Warden MCP lets your AI agent do the same, inside limits you set: [wardenprotocol.org/mcp](https://wardenprotocol.org/mcp).
:::

## Overview

In this section, you'll find an overview of the available **Warden networks**.

This page lists basic chain information: the **chain IDs** and supported **endpoints**. For more detailed information, refer to our validator guides in [Operate a node](/operate-a-node/introduction).

:::note
Warden networks use two chain IDs on different layers. The Cosmos chain ID is the primary network identifier and is used by validators and Cosmos tools. EVM wallets use only the EVM chain ID.
:::

## Mainnet

<table>
  <tr>
    <td>**Binary**</td>
    <td>[v1.0.1](https://github.com/warden-protocol/wardenprotocol/releases/tag/v1.0.1)</td>
  </tr>
  <tr>
    <td>Endpoints</td>
    <td>
      EVM: `https://evm.wardenprotocol.org/`<br />
      EVM WSS: `https://evm-ws.wardenprotocol.org/`<br />
      RPC: `https://rpc.wardenprotocol.org/`<br />
      REST: `https://api.wardenprotocol.org/`<br />
      gRPC: `https://grpc.wardenprotocol.org/`<br />
    </td>
  </tr>
  <tr>
    <td>**Cosmos chain ID**</td>
    <td>`warden_8765-1`</td>
  </tr>
  <tr>
    <td>**EVM chain ID**</td>
    <td>`8765`</td>
  </tr>
  <tr>
    <td>**Denomination**</td>
    <td>`award` (1 award = 10^-18 [$WARD](/ward/introduction))</td>
  </tr>
  <tr>
    <td>**Validator guides**</td>
    <td>[Operate a node: Mainnet](/category/mainnet)</td>
  </tr>
  <tr>
    <td>**Block explorer**</td>
    <td>[Warden Protocol explorer](https://explorer.wardenprotocol.org)</td>
  </tr>
</table>

## Barra testnet

<table>
  <tr>
    <td>**Binary**</td>
    <td>[v1.0.1](https://github.com/warden-protocol/wardenprotocol/releases/tag/v1.0.1)</td>
  </tr>
  <tr>
    <td>Endpoints</td>
    <td>
      EVM: `https://evm.barra.wardenprotocol.org/`<br />
      EVM WSS: `https://evm-ws.barra.wardenprotocol.org/`<br />
      RPC: `https://rpc.barra.wardenprotocol.org/`<br />
      REST: `https://api.barra.wardenprotocol.org/`<br />
      gRPC: `https://grpc.barra.wardenprotocol.org/`<br />
    </td>
  </tr>
  <tr>
    <td>**Cosmos chain ID**</td>
    <td>`barra_9191-1`</td>
  </tr>
  <tr>
    <td>**EVM chain ID**</td>
    <td>`9191`</td>
  </tr>
  <tr>
    <td>**Denomination**</td>
    <td>`award` (1 award = 10^-18 [$WARD](/ward/introduction))</td>
  </tr>
  <tr>
    <td>**Validator guides**</td>
    <td>[Operate a node: Barra testnet](/category/barra-testnet)</td>
  </tr>
  <tr>
    <td>**Faucet**</td>
    <td>[Barra faucet](https://faucet.wardenprotocol.org)</td>
  </tr>
</table>

## Add Warden as a custom network

You can add **Warden Mainnet** as a custom network to any **EVM-compatible wallet**:

1. In your preferred wallet, start adding a custom network.
2. Enter the following details:
   - **Network name**: `Warden Protocol` or `Warden Mainnet`
   - **EVM RPC URL**: `https://evm.wardenprotocol.org/`
   - **EVM chain ID**: `8765`
   - **Currency symbol**: `WARD`
3. Save.

For example, this is how to connect Warden Mainnet to [MetaMask](https://metamask.io):

![Open networks in MetaMask](../../static/img/networks-1.png)
![Add a custom network to MetaMask](../../static/img/networks-2.png)
![Adding Warden Protocol to MetaMask](../../static/img/networks-3.png)
