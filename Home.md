MelnormeEclipse
================

MelnormeEclipse is a framework for building Eclipse based IDEs for general purpose languages. It builds upon the Eclipse Platform to provide even more generic components and code infrastructure, that can then be customized or extended by each concrete IDE, making it easier to develop a full-fledged IDE. Some specific aspects of MelnormeEclipse:

* There is a focus on an IDE paradigm of using external tools for building, code completion, and any sort of language analysis. Most of MelnormeEclipse infrastructure is UI infrastructure, the rest of IDE engine functionality is usually driven by language-specific external tools.

* MelnormeEclipse is not linked to as a library, instead the whole source of MelnormeEclipse is embedded in the concrete IDE. This means each concrete IDE has its own version of MelnormeEclipse, which can be updated or modified separately. 

For more information, or to get started building an IDE based on MelnormeEclipse, see: https://github.com/bruno-medeiros/MelnormeEclipse/blob/master/README-MelnormeEclipse.md

#### Projects using MelnormeEclipse

 * DDT - http://ddt-ide.github.io/
 * RustDT - http://rustdt.github.io/
 * Goclipse - http://goclipse.github.io/
