# FundMe Foundry Project

This project is a smart contract developed as part of the Cyfrin Updraft course, designed to help me learn and apply professional web3 development practices. It's a "FundMe" application that allows users to send Ether to the contract owner, with donations being priced in USD.

## Description

The purpose of this project is to provide a hands-on learning experience by implementing a full-stack smart contract solution using the **Foundry** framework. I am learning to master key development skills, including:

* **Robust Testing:** The project includes a comprehensive test suite to ensure the contract's logic is sound and secure. This involves writing unit tests, integration tests, and forking tests to simulate real-world blockchain conditions.
* **Mocking:** I'm using mocking to simulate external dependencies, such as Chainlink's price feed, to enable effective and reproducible testing without relying on a live oracle.
* **Multi-Chain Deployment:** The project includes deployment scripts that are designed to be flexible and deployable to various EVM-compatible chains, demonstrating an understanding of different network configurations.
* **Gas Optimization & Best Practices:** The code is written with a focus on best practices, including gas efficiency and security considerations, as taught in the Cyfrin Updraft course.

This project is an excellent example of how Foundry enables developers to build, test, and deploy smart contracts in a modern, efficient, and professional manner.

## Getting Started

### Requirements

* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* [Foundry](https://getfoundry.sh/)

### Quickstart

1.  Clone the repository:
    ```bash
    git clone [your-repo-url]
    cd [your-repo-name]
    ```
2.  Install dependencies:
    ```bash
    forge install
    ```
3.  Compile the contract:
    ```bash
    forge build
    ```
4.  Run the tests:
    ```bash
    forge test
    ```
    
This video from Cyfrin Updraft provides a good overview of the Foundry FundMe course, highlighting the setup and key concepts. [Foundry Fund Me Project Setup](https://updraft.cyfrin.io/courses/foundry/foundry-fund-me/fund-me-project-setup)