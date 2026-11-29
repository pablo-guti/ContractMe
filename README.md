# ContractMe

ContractMe is a blockchain-based mobile application that integrates
smart contracts with a mobile front end developed using React Native
and Expo.

## Technologies Used

- Solidity
- Truffle
- Ganache
- React Native
- Expo
- Node.js

## Prerequisites

Before running the project, make sure you have the following tools installed:

- Node.js (v21.7.1 recommended for this project)
- npm
- Visual Studio Code
- Truffle
- Ganache
- Expo Go (SDK 50)

## 1. Smart Contract Compilation and Deployment

### Install Truffle

Install Truffle globally by running:

```bash
npm install -g truffle
```

### Install and Configure Ganache

Download and install Ganache from its official website:

https://archive.trufflesuite.com/ganache/

Launch Ganache GUI and ensure that it is running on the same port
specified in the `truffle-config.js` file.

### Compile and Deploy Smart Contracts

From the root directory of the project, run:

```bash
truffle compile
truffle migrate
```

> **Note:** The following compatibility warning may appear during
> contract deployment:

```text
This version of µWS is not compatible with your Node.js build:

Error: Cannot find module '../binaries/uws_win32_x64_120.node'
```

This warning can be ignored as long as the contracts compile and
deploy successfully.

### Configure Contract Artifacts

Once the smart contracts have been compiled and deployed, a JSON
artifact will be generated in the following directory:

```text
/build/contracts/
```

Copy the generated contract JSON file into:

```text
/Front-End-ContractMe/contracts/
```

> **Important:** This step is essential to enable communication
> between the mobile application and the deployed smart contract.

## 2. Front-End Installation and Configuration

### Install Project Dependencies

Open the project in Visual Studio Code and navigate to the
front-end directory:

```bash
cd Front-End-ContractMe
```

Install all required dependencies:

```bash
npm install
```

The Node.js version used during development was `21.7.1`.

### Install Expo Go

Download Expo Go on your Android or iOS device:

https://expo.dev/go

> **Important:** This project was developed using Expo SDK 50.
> Make sure you install a compatible version of Expo Go.

## 3. Running the Application

Start the Expo development server:

```bash
npx expo start
```

Once the server is running:

1. Open Expo Go on your mobile device.
2. Scan the QR code displayed in the terminal.
3. Wait for the application to load.
4. Ensure Ganache remains running while using the application.

Your mobile device must be able to reach the machine hosting
the local blockchain network.

## 4. Troubleshooting

If the application cannot connect to the blockchain network,
verify that:

- Ganache is running.
- The configured network port is correct.
- The smart contracts have been successfully deployed.
- The generated JSON contract artifact has been copied into
  the front-end contracts directory.
- The installed Expo Go version is compatible with Expo SDK 50.
- Your mobile device can access the local blockchain network.
