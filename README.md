# KLADCORE
### Open-Source Bitcoin Security Infrastructure

**Building a protective security layer that Bitcoin wallet developers can integrate into their applications.**

## What is KLADCORE?

KLADCORE is an open-source Bitcoin security project developing reusable protective capabilities for integration into existing Bitcoin wallets and applications.

Rather than creating another standalone wallet, KLADCORE aims to provide developers with security components that can help users maintain greater control over their Bitcoin when facing threats such as device seizure, surveillance, forced access or coercion.

## The Problem

Bitcoin self-custody gives individuals control over their funds, but it does not eliminate the risks people face in hostile or coercive situations.

A person may be forced to unlock a device, reveal wallet credentials or surrender access to their funds. Conventional wallet security does not necessarily address these circumstances.

People need more than the ability to hold their own keys. They also need tools designed with real-world threats and personal safety in mind.

## What We Are Building

KLADCORE is developing a reusable security SDK for Bitcoin wallet developers.

Our initial areas of focus include:

- **Protective access mechanisms:** Exploring ways to strengthen wallet access controls in situations involving threats or forced access.
- **Decoy wallet capabilities:** Developing and evaluating mechanisms that may provide an alternative wallet view under coercion.
- **Privacy-conscious design:** Reducing unnecessary exposure of sensitive user and financial information.
- **Secure key management:** Supporting approaches that preserve user control over private keys and funds.
- **Developer integration tools:** Providing SDK components, interfaces, documentation and examples to help developers integrate supported capabilities.

These capabilities are under development. Their effectiveness and limitations will require careful threat modelling, testing and independent security review.

## From KLADPAY to KLADCORE

KLADCORE builds on an earlier Bitcoin wallet prototype called **KLADPAY**.

KLADPAY explored a standalone wallet with integrated protective features, including protective access mechanisms and decoy wallet functionality. However, these capabilities were tied to the wallet itself.

We are now taking a different architectural approach: separating the protective and security components from the standalone wallet and developing them into a reusable SDK.

This means existing Bitcoin wallet developers could integrate these capabilities without having to adopt an entirely new wallet.

KLADCORE therefore builds on the initial KLADPAY prototype while expanding its potential reach from a single wallet to the wider Bitcoin ecosystem.

## Who We Serve

KLADCORE is being developed with the needs of people who may face heightened financial and digital security risks in mind, including:

- Human rights defenders and activists.
- Journalists and independent media workers.
- Community organisers and civil society groups.
- Women and individuals facing financial coercion.
- Bitcoin wallet developers and open-source contributors.

Our ambition is to make stronger security capabilities more accessible to both developers and the people who rely on their applications.

## Our Principles

**Non-custodial:** Users should retain control of their Bitcoin and private keys. KLADCORE is not intended to take custody of funds.

**Privacy-conscious:** Security design should minimise unnecessary exposure of sensitive information.

**Open development:** The core SDK and selected security components are intended to be publicly available under an appropriate open-source licence.

**Practical security:** Features must be evaluated against realistic threats, tested and reviewed. No single mechanism can guarantee protection against every form of coercion or surveillance.

**Developer accessibility:** Security capabilities should be reusable and practical to integrate into existing Bitcoin applications.

## Development Roadmap

The project is planned around five stages:

1. **Research and Architecture:** Threat modelling, technical requirements and SDK design.
2. **Core Development:** Refactoring and developing the initial protective security components.
3. **Integration and Testing:** Building integration tools, examples and a reference implementation.
4. **Security and Community Review:** Testing, independent security assessment and feedback from developers and potential beneficiaries.
5. **Refinement and Release:** Improving the SDK and publishing the open-source components and documentation.

 Current Status

KLADCORE is in its early development stage.

It builds on exploratory work from the KLADPAY wallet prototype. The transition to a reusable SDK requires further research, architectural work, development and testing.

The project is not yet a production-ready security SDK.

## Contributing

We welcome interest from Bitcoin developers, security researchers, privacy engineers and open-source contributors who want to help build more protective Bitcoin infrastructure.

Further contribution guidelines will be published as development progresses.

## Licence

The core SDK and selected security components are intended to be released under an appropriate open-source licence. Licence details will be published alongside the relevant code.
