# Welcome to triggerByLayers package!
## Background
Salesforce allows to do a lot with simple, point and click functionalities: validation rule, lightning flow, process builder - just to mention a few of them. This is great because small projects can be done without a line of code. On the other hands, for medium-large sized projects Apex code becomes essential, and Apex triggers grow to encapsulate different functionalities: from related-objects complex logics to integrations with external systems. Organizing Apex code with patterns becomes a key point to succeed in large projects with tens of integrations. Apex is an object oriented language that allows polymorphism: this is enough to design proper code architectures.

Different patterns for Apex triggers are available on the web. They are based on the so-called trigger handlers and allow to enforce the _one trigger per object_ constraint and to avoid making a mess between contexts (before insert, before update...). Based on personal experience, these patterns are not enough to handle big projects: trigger handlers end up becoming very large classes that perform several different logics. The result: confusion with codes difficult to read and maintain.

## Our solution
This package aims to provide a small and easy to understand architecture for triggers. The principle is to organize the code by functionalities enforcing the single responsibility principle. A class does make sense only if it performs one thing - and it performs this thing well. The idea is to subdivide the contexts of Apex triggers in single independent computing units with a precise order of execution. Each computing unit can be simply deactivated in the platform, without code modifications.

The complexity concerning contexts, execution order, activation/deactivation is shifted from code to a custom metadata, where the single units of code (we call them "Layers") are registered. In that way, a technical leader designs the functionality placing it in the right context, and the developer works only on the Layer: a class with a precise structure.

This wiki takes you through setting up a trigger with a layer. More details concerning the metadata of the package are available for a deeper understanding.

