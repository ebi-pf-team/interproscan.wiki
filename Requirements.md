# InterProScan 5 Requirements

Version 5 of InterProScan is being developed with the aim of delivering an open, flexible and modular software architecture. This will help to achieve the following goals:

  * Ensuring that InterProScan can be installed with relative ease by a third party on a wide variety of hardware architectures and clustering environments, with specific requirements for InterProScan to run on local area networks (LANs), [Platform LSF](http://www.platform.com/), [PBS](http://www.pbsgridworks.com/Product.aspx?id=11) (Portable Batch System) and [Sun Grid Engine](http://gridengine.sunsource.net/). This is an important requirement for many groups that analyse vast number of sequences, or who are dealing with commercially sensitive sequence data.
  * Ensuring that adding additional member database support to InterProScan will be relatively simple, relying primarily on configuration rather than writing new code for minor changes, or relatively easy coding for more complex changes.
  * Ensuring that the steps involved in any member database pipeline (e.g. the running of binaries, parsing of output, saving of raw results and performing post-processing) are modular and can be run separately, under the control of simple configuration. This will have the added benefit of promoting code reuse.
  * Ensuring that InterProScan can be fitted into a wider third-party pipeline, perhaps being run as a stand-alone process called from the command line.

  * [Home](https://github.com/ebi-pf-team/interproscan/wiki)
  * [Implementation](Implementation)
