This document describes the node attributes that this tool looks at when trying to extract proteins/genes from a network. The actual parsing logic can be found starting in [downloadNetworks](https://github.com/ndexbio/ndex-enrichment-rest/blob/cd131f55ea0ea65d14488cbe5a55cb1b9398e5a3/src/main/java/org/ndexbio/enrichment/rest/App.java#L377)

Extracting genes/proteins can be done in two ways: **Via Node Attributes**, or **Configuration Mapping**. Both are explained below




# Via Node Attributes

This is the classic way of denoting nodes that are proteins/genes. In this approach the code looks for specific node attributes. It is assumed the proteins/genes have a format matching this regex: ``(^[A-Z][A-Z0-9-]*$)|(^C[0-9]+orf[0-9]+$)`` and can optional have the prefix ``hgnc.symbol:`` 

## type node attribute

To denote a note contains one or more proteins/genes a node attribute of type ``string`` named ``type`` (case is ignored) must be added to the node with the following possible values (case is ignored):

* ``gene`` or ``protein`` or ``geneproduct`` - Denotes the node ``name`` contains a valid gene/protein symbol matching **regex** noted above

* ``complex`` or ``proteinfamily`` or ``compartment`` - Denotes node is a complex containing more then one protein/gene that is stored in another node attribute of type ``list_of_string`` named ``member`` that contains one or more genes/proteins that match **regex** noted above




# Configuration Mapping