Software Catalogue of Tests
===========================

.. page-authors::
    Maria Grazia Santangelo
    Jozefina Sadowska


The following catalogue lists the 11 Software Tests implementing the metrics described in :doc:`Software Evaluation Metrics <dmp-software-evaluation-metrics>`.


.. list-table::
   :header-rows: 1
   :class: small-table

   * - No.
     - Test ID
     - Title
   * - S1
     - T-SF-001
     - :ref:`Check software name is declared <software-test-1>`
   * - S2
     - T-SF-002
     - :ref:`Check software description is declared <software-test-2>`
   * - S3
     - T-SF-003
     - :ref:`Check software release date is declared <software-test-3>`
   * - S4
     - T-SF-004
     - :ref:`Check software application category is declared <software-test-4>`
   * - S5
     - T-SF-005
     - :ref:`Check software code repository is declared <software-test-5>`
   * - S6
     - T-SF-006
     - :ref:`Check software registry identifier is declared <software-test-6>`
   * - S7
     - T-SF-007
     - :ref:`Check software author is declared <software-test-7>`
   * - S8
     - T-SF-008
     - :ref:`Check software contributor is declared <software-test-8>`
   * - S9
     - T-SF-009
     - :ref:`Check software contributor role is declared <software-test-9>`
   * - S10
     - T-SF-010
     - :ref:`Check software license is declared and recognised <software-test-10>`
   * - S11
     - T-SF-011
     - :ref:`Check Software Heritage identifier (SWHID) is declared <software-test-11>`


----


.. _software-test-1:

Test S1: Check software name is declared
----------------------------------------

:Test ID: T-SF-001
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-001
:Implements: :ref:`Metric S1: Software name is declared in the maDMP <software.name.co.1>`

Description
^^^^^^^^^^^

Checks whether each software entity declared in the maDMP contains a non-empty name.

Input
^^^^^

- Software entries in the `dataset` array of the maDMP JSON.
- Software type (`type = "software"`).
- Software name (`title`).

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Extract all entries from the `dataset` array where `type = "software"`.
3. If no software entries are found, return not applicable.
4. For each software entry, check whether the `title` field is present.
5. Verify that the `title` value is a non-empty string and does not consist exclusively of whitespace.
6. Return pass if all software entries contain a valid, non-empty title; otherwise, return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-001",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-name-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check software name is declared"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each software entity declared in the maDMP contains a non-empty name."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "software name"
          },
          {
            "@language": "en",
            "@value": "software identification"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-001"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.name.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }


----

.. _software-test-2:

Test S2: Check software description is declared
-----------------------------------------------

:Test ID: T-SF-002
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-002
:Implements: :ref:`Metric S2: Software description is declared in the maDMP <software.description.co.1>`

Description
^^^^^^^^^^^

Checks whether each software entity declared in the maDMP contains a non-empty description.

Input
^^^^^

- Software entries in the `dataset` array of the maDMP JSON.
- Software type (`type = "software"`).
- Software description (`description`).

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Extract all entries from the `dataset` array where `type = "software"`.
3. If no software entries are found, return not applicable.
4. For each software entry, check whether the `description` field is present.
5. Verify that the `description` value is a non-empty string and does not consist exclusively of whitespace.
6. Return pass if all software entries contain a valid, non-empty description; otherwise, return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-002",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-description-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check software description is declared"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each software entity declared in the maDMP contains a non-empty description."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "software description"
          },
          {
            "@language": "en",
            "@value": "software documentation"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-002"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.description.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }


----

.. _software-test-3:

Test S3: Check software release date is declared
------------------------------------------------

:Test ID: T-SF-003
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-003
:Implements: :ref:`Metric S3: Software release date is declared in the maDMP <software.release.co.1>`

Description
^^^^^^^^^^^

Checks whether each software entity declared in the maDMP contains a valid release date.

Input
^^^^^

- Software entries in the `dataset` array of the maDMP JSON.
- Software type (`type = "software"`).
- Software release date (`issued`).

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Extract all entries from the `dataset` array where `type = "software"`.
3. If no software entries are found, return not applicable.
4. For each software entry, check whether the `issued` field is present.
5. Verify that the `issued` value is a valid date expressed in the format specified by the maDMP data model (ISO 8601).
6. Return pass if all software entries contain a valid release date; otherwise return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-003",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-release-date-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check software release date is declared"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each software entity declared in the maDMP contains a valid release date."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "software release"
          },
          {
            "@language": "en",
            "@value": "release date"
          },
          {
            "@language": "en",
            "@value": "software version"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-003"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.release.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }


----

.. _software-test-4:

Test S4: Check software application category is declared
--------------------------------------------------------

:Test ID: T-SF-004
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-004
:Implements: :ref:`Metric S4: Software application category is declared in the maDMP <software.category.co.1>`

Description
^^^^^^^^^^^

Checks whether each software entity declared in the maDMP contains at least one application category.

Input
^^^^^

- Software entries in the `dataset` array.
- Software type: `type = "software"`.
- Application category field: `application_category`.

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Select all entries in the `dataset` array where `type` is equal to `"software"`.
3. If no software entries are found, return not applicable.
4. For each software entry, check whether `application_category` is present and contains at least one non-empty string value.
5. Return pass if every software entry contains at least one non-empty application category; otherwise, return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-004",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-application-category-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check software application category is declared"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each software entity declared in the maDMP contains at least one non-empty application category."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "application category"
          },
          {
            "@language": "en",
            "@value": "software classification"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-004"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.category.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }


----

.. _software-test-5:

Test S5: Check software code repository is declared
---------------------------------------------------

:Test ID: T-SF-005
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-005
:Implements: :ref:`Metric S5: Software code repository is declared in the maDMP <software.repository.co.1>`

Description
^^^^^^^^^^^

Checks whether each software entity declared in the maDMP contains a non-empty and syntactically valid code repository URL.

Input
^^^^^

- Software entries in the `dataset` array.
- Software type: `type = "software"`.
- Code repository field: `code_repository`.

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Select all entries in the `dataset` array where `type` is equal to `"software"`.
3. If no software entries are found, return not applicable.
4. For each software entry, check whether `code_repository` is present and contains a non-empty string.
5. Validate that the value is a syntactically valid URL, including an appropriate scheme such as `https://`.
6. Return pass if every software entry contains a valid repository URL; otherwise, return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-005",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-code-repository-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check software code repository is declared"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each software entity declared in the maDMP contains a non-empty and syntactically valid code repository URL."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "code repository"
          },
          {
            "@language": "en",
            "@value": "source code"
          },
          {
            "@language": "en",
            "@value": "repository URL"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-005"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.repository.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }


----

.. _software-test-6:

Test S6: Check software registry identifier is declared
-------------------------------------------------------

:Test ID: T-SF-006
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-006
:Implements: :ref:`Metric S6: Software registry identifier is declared in the maDMP <software.registry.co.1>`

Description
^^^^^^^^^^^

Checks whether each software entity declared in the maDMP contains at least one registry identifier.

Input
^^^^^

- Software entries in the `dataset` array.
- Software type: `type = "software"`.
- Registry identifier field: `dataset_id`.

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Select all entries in the `dataset` array where `type` is equal to `"software"`.
3. If no software entries are found, return not applicable.
4. For each software entry, check whether `dataset_id` is present and contains at least one identifier object with non-empty identifier information.
5. Return pass if every software entry contains at least one registry identifier; otherwise, return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-006",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-registry-identifier-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check software registry identifier is declared"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each software entity declared in the maDMP contains at least one registry identifier."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "registry identifier"
          },
          {
            "@language": "en",
            "@value": "software identification"
          },
          {
            "@language": "en",
            "@value": "persistent identifier"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-006"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.registry.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }


----

.. _software-test-7:

Test S7: Check software author is declared
------------------------------------------

:Test ID: T-SF-007
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-007
:Implements: :ref:`Metric S7: Software author is declared in the maDMP <software.author.co.1>`

Description
^^^^^^^^^^^

Checks whether each software entity declared in the maDMP contains at least one author entry.

Input
^^^^^

- Software entries in the `dataset` array.
- Software type: `type = "software"`.
- Author field: `creator`.

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Select all entries in the `dataset` array where `type` is equal to `"software"`.
3. If no software entries are found, return not applicable.
4. For each software entry, check whether `creator` is present and contains at least one non-empty author object.
5. Return pass if every software entry contains at least one author; otherwise, return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-007",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-author-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check software author is declared"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each software entity declared in the maDMP contains at least one author entry."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "software author"
          },
          {
            "@language": "en",
            "@value": "software authorship"
          },
          {
            "@language": "en",
            "@value": "creator attribution"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-007"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.author.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }


----

.. _software-test-8:

Test S8: Check software contributor is declared
-----------------------------------------------

:Test ID: T-SF-008
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-008
:Implements: :ref:`Metric S8: Software contributor is declared in the maDMP <software.contributor.co.1>`

Description
^^^^^^^^^^^

Checks whether each software entity declared in the maDMP contains at least one contributor entry.

Input
^^^^^

- Software entries in the `dataset` array.
- Software type: `type = "software"`.
- Contributor field: `contributor`.

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Select all entries in the `dataset` array where `type` is equal to `"software"`.
3. If no software entries are found, return not applicable.
4. For each software entry, check whether `contributor` is present and contains at least one non-empty contributor object.
5. Return pass if every software entry contains at least one contributor; otherwise, return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-008",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-contributor-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check software contributor is declared"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each software entity declared in the maDMP contains at least one contributor entry."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "software contributor"
          },
          {
            "@language": "en",
            "@value": "software contribution"
          },
          {
            "@language": "en",
            "@value": "contributor attribution"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-008"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.contributor.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }


----

.. _software-test-9:

Test S9: Check software contributor role is declared
----------------------------------------------------

:Test ID: T-SF-009
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-009
:Implements: :ref:`Metric S9: Software contributor role is declared in the maDMP <software.contributor.role.co.1>`

Description
^^^^^^^^^^^

Checks whether each contributor associated with a software entity declared in the maDMP has at least one specified role.

Input
^^^^^

- Software entries in the `dataset` array.
- Software type: `type = "software"`.
- Contributor field: `contributor`.
- Contributor role field: `contributor.role`.

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Select all entries in the `dataset` array where `type` is equal to `"software"`.
3. If no software entries are found, return not applicable.
4. Inspect the `contributor` arrays of all selected software entries.
5. If no contributors are declared across the selected software entries, return not applicable.
6. For each declared contributor, check whether the `role` field contains at least one non-empty string value.
7. Return pass if every declared contributor has at least one non-empty role; otherwise, return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-009",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-contributor-role-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check software contributor role is declared"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each declared contributor associated with a software entity in the maDMP has at least one non-empty role. Returns not applicable if no software entities or no contributors are declared."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "software contributor"
          },
          {
            "@language": "en",
            "@value": "contributor role"
          },
          {
            "@language": "en",
            "@value": "contribution attribution"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-009"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.contributor.role.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }


----

.. _software-test-10:

Test S10: Check software license is declared and recognised
-----------------------------------------------------------

:Test ID: T-SF-010
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-010
:Implements: :ref:`Metric S10: Software license is declared in the maDMP <software.license.co.1>`

Description
^^^^^^^^^^^

Checks whether each software entity declared in the maDMP contains at least one non-empty license URL and whether all declared licenses are recognised in the SPDX License List and included in the set of licenses accepted for software.

Input
^^^^^

- Software entries in the `dataset` array.
- Software type identifier: `type = "software"`.
- License field: `license`.

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Select all entries in the `dataset` array where `type` is equal to `"software"`.
3. If no software entries are found, return not applicable.
4. For each selected software entry, inspect the `license` field.
5. Check that the field contains at least one non-empty license URL.
6. Verify that each declared license URL identifies a license included in the SPDX License List and recognised as a software license.
7. Return pass if all software entries satisfy both conditions; otherwise, return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-010",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-license-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check software license is declared and recognised"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each software entity declared in the maDMP contains at least one non-empty license URL and whether the declared license is recognised as a software license according to the SPDX License List."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "software license"
          },
          {
            "@language": "en",
            "@value": "software licensing"
          },
          {
            "@language": "en",
            "@value": "SPDX"
          },
          {
            "@language": "en",
            "@value": "license identification"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-010"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.license.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }


----

.. _software-test-11:

Test S11: Check Software Heritage identifier (SWHID) is declared
----------------------------------------------------------------

:Test ID: T-SF-011
:Persistent URI: https://w3id.org/dmp/evaluation/test/T-SF-011
:Implements: :ref:`Metric S11: Software Heritage identifier (SWHID) is declared in the maDMP <software.swhid.co.1>`

Description
^^^^^^^^^^^

Checks whether each software entity declared in the maDMP contains at least one non-empty and validly formatted Software Heritage persistent identifier (SWHID) in the `related_identifier` field.

Input
^^^^^

- Software entries in the `dataset` array.
- Software type identifier: `type = "software"`.
- Related identifier field: `related_identifier`.
- Software Heritage identifier (SWHID).

Output
^^^^^^

pass/fail/not applicable

Procedure
^^^^^^^^^

1. Parse the maDMP JSON document.
2. Select all entries in the `dataset` array where `type` is equal to `"software"`.
3. If no software entries are found, return not applicable.
4. For each selected software entry, inspect the `related_identifier` field.
5. Identify the related identifier corresponding to a Software Heritage identifier (SWHID).
6. Check that at least one SWHID is declared for each software entry.
7. Verify that the SWHID is non-empty and complies with the expected Software Heritage identifier format.
8. Return pass if every software entry contains at least one validly formatted SWHID; otherwise, return fail.

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/test/T-SF-011",
        "@type": "ftr:Test",
        "dcterms:identifier": "software-swhid-specified-json",
        "dcterms:title": {
          "@language": "en",
          "@value": "Check Software Heritage identifier (SWHID) is declared"
        },
        "dcterms:description": {
          "@language": "en",
          "@value": "Checks whether each software entity declared in the maDMP contains at least one non-empty and validly formatted Software Heritage persistent identifier (SWHID) in the related_identifier field."
        },
        "dcat:keyword": [
          {
            "@language": "en",
            "@value": "research software"
          },
          {
            "@language": "en",
            "@value": "Software Heritage"
          },
          {
            "@language": "en",
            "@value": "SWHID"
          },
          {
            "@language": "en",
            "@value": "persistent identifier"
          },
          {
            "@language": "en",
            "@value": "related identifier"
          },
          {
            "@language": "en",
            "@value": "maDMP"
          },
          {
            "@language": "en",
            "@value": "completeness"
          }
        ],
        "vivo:abbreviation": {
          "@value": "T-SF-011"
        },
        "dcterms:license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcat:version": {
          "@value": "0.0.1"
        },
        "adms:versionNotes": {
          "@language": "en",
          "@value": "Initial template version"
        },
        "ftr:status": {
          "@language": "en",
          "@value": "Ready"
        },
        "dcat:publisher": {
          "@id": "https://ostrails.eu"
        },
        "sio:SIO_000233": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.swhid.co.1"
        },
        "dpv:isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        }
      }
