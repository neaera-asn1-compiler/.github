ASN1JVM is a new ASN.1 compiler by Neaera Consulting.  It includes a nearly complete implementation of ASN.1.

Target languages fully supported:

- Java
- Kotlin
- Dart
- C++
- TypeScript
- Lua (Wireshark plugins)

Target languages coming soon:

- Go
- Rust

Encodings supported:

- UPER and APER - Packed Encoding Rules
- OER - Octet Encoding Rules
- BER and DER - Basic Encoding Rules
- JER - JSON Encoding Rules
- XER - XML Encoding Rules

The level of support of the ASN.1 recommentations is very high:

![open test suite results for asn1jvm](./results-by-recommendation-overall.svg)

For more information about getting access to the ASN1JVM compiler contact us at:  

[CONTACT FORM]

This organiation contains the open source runtime libraries and test tools for the compiler.

For some examples of codecs made with the compiler, see the neaera-cvtools org:

- j2735-2024-ts - Complete SAE J2735 (2024) codec in Typescript (UPER, JER, and XER)
- j2735-2024-kt - Complete SAE J2735 (2024) codec in Kotlin (UPER, JER, and XER)
- ieee1609-2-2022-ts - Complete IEEE 1609.2 (2022) SCMS codec in TypeScript
- ieee1609-3-2020-ts - Complete IEEE 1609.3 (2020) WAVE codce in TypeScript

The USDOT jpo-asn-pojos project (which include JER and XER codecs for) was made with an earlier version of the compiler.
