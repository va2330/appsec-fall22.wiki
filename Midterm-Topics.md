# Midterm topics

## Secure Development

* Compilation and preprocessor
* Makefile
* Basics of C: loop, flow, function, Macros, variables, operations, arrays, pointers, casting, structure, memory allocation
* Undefined behavior in C
* Version Control (with a focus on Git)
* Compiled vs Interpreted
* Testing
* Continuous Integration
* Fuzzing/Fuzzers: Blackbox, GrayBox, Whitebox, mutation-based, intelligent, state/data modeling, fuzzing phases
* Code analysis techniques and pros/cons 
* Symbolic Execution: fundamentals, examples, limitations
* Concolic Execution/testing
* Code review: mechanism, components, checklist

## Cloud Security

* Container vs Virtualization
* Docker security modules: namespaces, cgroups, capabilities, Seccomp, AppArmor & SELinux, docker engine secure access/authorization plugin, image scanning, docker security best practices
* BFP/eBPF: Applications and use cases, Characteristics of the BPF VM and its safety, filter structures (filter and data), instruction set (including jump), Macros, return action, installing filters, review and understanding the examples: filter arch, deny open, control open. 
* TUF: roles and their usage and responsibilities
* Hashicorp vs docker secret
* Hashicorp workflow
* SPIFFE: what it is and what it isn't, authentication models, SPIFFE vs SPIRE, the Workload authentication process
* Kubernetes: what it is and what it isn't, Kubernetes secret pros/cons, Network segmentation
* Istio: what it is and what it isn't, use cases, TLS vs mTLS, Mixer-Pilot-Citadel roles
* Cloud security concerns in different layers: network, host, application, storage
* Data life cycle and privacy concerns 
* Cloud security data best practices

## Web Security

* Fundamentals: visiting a webpage, URL anatomy, Web threat model
* Attacks: XSS types (reflective, stored, DOM-based), CSRF, clickjacking
* Cookies: authentication & use case, HttpOnly
* Phishing: character tricks, spear phishing, password phishing
* Misc: content stealing, thinking like an attacker, remote scripting
* Origin: domain relaxation, cross-origin network requests 