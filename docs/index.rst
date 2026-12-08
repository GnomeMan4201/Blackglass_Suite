Blackglass Suite
================

Research scope
--------------

Blackglass Suite is a controlled-lab security research repository. This
documentation describes maintenance, authorization boundaries, and evidence
standards; it is not an operational guide.

Authorization and containment
-----------------------------

* Limit research to explicitly authorized, isolated environments.
* Do not run experimental artifacts against production systems or third parties.
* Keep real credentials, personal data, and sensitive laboratory records out of
  published artifacts.
* Treat experimental outputs as potentially unsafe; preserve them only in
  access-controlled storage where required.

Verification and limitations
----------------------------

A successful documentation build establishes that these pages render. It does
not validate the behavior, safety, effectiveness, or compatibility of the
research software.

Record verification against an exact source revision, including the environment,
commands, outcomes, and limitations. Report missing or failed tests rather than
converting them into passing results. Review security concerns privately using
the repository's security policy.

Maintaining these pages
-----------------------

Run the documentation build from this directory with Sphinx and GNU Make
installed::

   make html

The build fails on Sphinx warnings. Generated HTML is written to
``_build/html``. Building locally does not deploy the documentation.
