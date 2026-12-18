Software Evaluation Metrics
===========================

.. page-authors::
    Maria Grazia Santangelo
    Jozefina Sadowska

The following catalogue lists the Evaluation Metrics of maDMP according to the :doc:`Software Extension for maDMPs <extensions/software-extension>`. The completeness metrics may require the declaration of metadata fields that are optional in the Software Extension (cardinality 0..1 or 0..\*). A FAIL result indicates that the metadata completeness criterion is not met; it does not necessarily indicate a violation of the maDMP schema.


.. list-table::
   :header-rows: 1
   :class: small-table

   * - No.
     - ID
     - Title
   * - S1
     - software.name.co.1
     - :ref:`Software name is declared in the maDMP <software.name.co.1>`
   * - S2
     - software.description.co.1
     - :ref:`Software description is declared in the maDMP <software.description.co.1>`
   * - S3
     - software.release.co.1
     - :ref:`Software release date is declared in the maDMP <software.release.co.1>`
   * - S4
     - software.category.co.1
     - :ref:`Software application category is declared in the maDMP <software.category.co.1>`
   * - S5
     - software.repository.co.1
     - :ref:`Software code repository is declared in the maDMP <software.repository.co.1>`
   * - S6
     - software.registry.co.1
     - :ref:`Software registry identifier is declared in the maDMP <software.registry.co.1>`
   * - S7
     - software.author.co.1
     - :ref:`Software author is declared in the maDMP <software.author.co.1>`
   * - S8
     - software.contributor.co.1
     - :ref:`Software contributor is declared in the maDMP <software.contributor.co.1>`
   * - S9
     - software.contributor.role.co.1
     - :ref:`Software contributor role is declared in the maDMP <software.contributor.role.co.1>`
   * - S10
     - software.license.co.1
     - :ref:`Software license is declared in the maDMP <software.license.co.1>`
   * - S11
     - software.swhid.co.1
     - :ref:`Software Heritage identifier (SWHID) is declared in the maDMP <software.swhid.co.1>`


----


.. _software.name.co.1:

Metric S1: Software name is declared in the maDMP
-------------------------------------------------

:Metric ID: software.name.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.name.co.1
:Dimension: Completeness

Title
^^^^^

Software name is declared in the maDMP

Narrative
^^^^^^^^^

Checks whether the name of each software entity declared in the maDMP is explicitly specified.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether each software entity included in the maDMP is clearly identified through an explicitly declared name, supporting its identification, distinction and discovery.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each software entry in the `dataset` array, identified by `"type": "software"`, contains a `title` field with a non-empty string value.

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one software entry in the `dataset` array, identified by `"type": "software"`, does not contain a `title` field or has an empty, null, non-string or whitespace-only value.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

No software entities are declared in the maDMP.

Tests
^^^^^

- :ref:`Test S1: Check software name is declared <software-test-1>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.name.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.name.co.1",
        "title": {
          "@language": "en",
          "@value": "Software name is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software identification information in the maDMP by checking whether the name of each software entity is explicitly specified."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-001"
        },
        "abbreviation": {
          "@value": "software.name.co.1-M"
        },
        "keyword": [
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.name.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }


----

.. _software.description.co.1:

Metric S2: Software description is declared in the maDMP
--------------------------------------------------------

:Metric ID: software.description.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.description.co.1
:Dimension: Completeness

Title
^^^^^

Software description is declared in the maDMP

Narrative
^^^^^^^^^

Evaluates the completeness of software descriptive information in the maDMP by checking whether a description is provided for each software entity.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether software entities included in the maDMP are accompanied by descriptive information that helps explain their purpose, functionality and intended use, supporting their understanding and discovery.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each software entry in the `dataset` array, identified by `"type": "software"`, contains a `description` field with a non-empty string value.

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one software entry in the `dataset` array, identified by `"type": "software"`, does not contain a `description` field or has an empty, null, non-string or whitespace-only value.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

No software entities are declared in the maDMP.

Tests
^^^^^

- :ref:`Test S2: Check software description is declared <software-test-2>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.description.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.description.co.1",
        "title": {
          "@language": "en",
          "@value": "Software description is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software descriptive information in the maDMP by checking whether a description is provided for each software entity."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-002"
        },
        "abbreviation": {
          "@value": "software.description.co.1-M"
        },
        "keyword": [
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.description.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }


----

.. _software.release.co.1:

Metric S3: Software release date is declared in the maDMP
---------------------------------------------------------

:Metric ID: software.release.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.release.co.1
:Dimension: Completeness

Title
^^^^^

Software release date is declared in the maDMP

Narrative
^^^^^^^^^

Evaluates the completeness of software release information in the maDMP by checking whether the release date of each software entity is explicitly specified.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether software entities included in the maDMP are associated with an explicitly declared release date, supporting the identification of software versions and providing temporal context about their availability.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each software entry in the `dataset` array, identified by `"type": "software"`, contains an `issued` field with a valid date value.

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one software entry in the `dataset` array, identified by `"type": "software"`, does not contain an `issued` field or has a null, invalid or incorrectly formatted date value.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

No software entities are declared in the maDMP.

Tests
^^^^^

- :ref:`Test S3: Check software release date is declared <software-test-3>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.release.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.release.co.1",
        "title": {
          "@language": "en",
          "@value": "Software release date is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software release information in the maDMP by checking whether the release date of each software entity is explicitly specified."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-003"
        },
        "abbreviation": {
          "@value": "software.release.co.1-M"
        },
        "keyword": [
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.release.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }


----

.. _software.category.co.1:

Metric S4: Software application category is declared in the maDMP
-----------------------------------------------------------------

:Metric ID: software.category.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.category.co.1
:Dimension: Completeness

Title
^^^^^

Software application category is declared in the maDMP

Narrative
^^^^^^^^^

Evaluates the completeness of software classification information in the maDMP by checking whether at least one application category is specified for each software entity.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether software entities included in the maDMP are classified according to their application domain or purpose, supporting their categorisation, discovery and reuse.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each software entry in the `dataset` array, identified by `"type": "software"`, contains at least one non-empty string value in the `application_category` field.

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one software entry identified as software does not contain the `application_category` field, or the field contains no non-empty string values.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

No software entities are declared in the maDMP.

Tests
^^^^^

- :ref:`Test S4: Check software application category is declared <software-test-4>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.category.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.category.co.1",
        "title": {
          "@language": "en",
          "@value": "Software application category is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software classification information in the maDMP by checking whether at least one application category is specified for each software entity."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-004"
        },
        "abbreviation": {
          "@value": "software.category.co.1-M"
        },
        "keyword": [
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.category.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }


----

.. _software.repository.co.1:

Metric S5: Software code repository is declared in the maDMP
------------------------------------------------------------

:Metric ID: software.repository.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.repository.co.1
:Dimension: Completeness
:See also: :ref:`Version Control Practices for Software <store.comp.3>`

Title
^^^^^

Software code repository is declared in the maDMP

Narrative
^^^^^^^^^

Evaluates the completeness of software source code location information in the maDMP by checking whether a code repository URL is provided for each software entity.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether software entities included in the maDMP are associated with a declared code repository location, supporting access to their source code, inspection, reuse and further development.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each software entry in the `dataset` array, identified by `"type": "software"`, contains a `code_repository` field with a non-empty URL string.

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one software entry identified as software does not contain the `code_repository` field, or the field contains an empty, null or invalid URL value.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

No software entities are declared in the maDMP.

Tests
^^^^^

- :ref:`Test S5: Check software code repository is declared <software-test-5>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.repository.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.repository.co.1",
        "title": {
          "@language": "en",
          "@value": "Software code repository is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software source code location information in the maDMP by checking whether a code repository URL is provided for each software entity."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-005"
        },
        "abbreviation": {
          "@value": "software.repository.co.1-M"
        },
        "keyword": [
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.repository.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }


----

.. _software.registry.co.1:

Metric S6: Software registry identifier is declared in the maDMP
----------------------------------------------------------------

:Metric ID: software.registry.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.registry.co.1
:Dimension: Completeness

Title
^^^^^

Software registry identifier is declared in the maDMP

Narrative
^^^^^^^^^

Evaluates the completeness of software identification information in the maDMP by checking whether at least one registry identifier is provided for each software entity.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether software entities included in the maDMP are associated with registry identifiers, supporting their unambiguous identification, retrieval and discovery across software registries.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each software entry in the `dataset` array, identified by `"type": "software"`, contains at least one registry identifier in the `dataset_id` field. The identifier must be represented by a non-empty identifier object.

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one software entry identified as software does not contain the `dataset_id` field, or the field does not contain at least one non-empty identifier object.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

No software entities are declared in the maDMP.

Tests
^^^^^

- :ref:`Test S6: Check software registry identifier is declared <software-test-6>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.registry.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.registry.co.1",
        "title": {
          "@language": "en",
          "@value": "Software registry identifier is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software identification information in the maDMP by checking whether at least one registry identifier is provided for each software entity."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-006"
        },
        "abbreviation": {
          "@value": "software.registry.co.1-M"
        },
        "keyword": [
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.registry.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }


----

.. _software.author.co.1:

Metric S7: Software author is declared in the maDMP
---------------------------------------------------

:Metric ID: software.author.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.author.co.1
:Dimension: Completeness
:See also: :ref:`Software Dataset Author Declared <soft.auth.co.3>`

Title
^^^^^

Software author is declared in the maDMP

Narrative
^^^^^^^^^

Evaluates the completeness of software authorship information in the maDMP by checking whether at least one author is specified for each software entity.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether software entities included in the maDMP are associated with at least one declared author, supporting attribution, recognition of intellectual contributions and identification of the individuals or organisations responsible for creating the software.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each software entry in the `dataset` array, identified by `"type": "software"`, contains at least one author entry in the `creator` field. The author entry must be represented by a non-empty object containing at least one non-empty identifying value.

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one software entry identified as software does not contain the `creator` field, or the field does not contain at least one non-empty author object.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

No software entities are declared in the maDMP.

Tests
^^^^^

- :ref:`Test S7: Check software author is declared <software-test-7>`
- See also: :ref:`Test 62: Check contributor for author role when dataset type is software <dmp-test-62>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.author.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.author.co.1",
        "title": {
          "@language": "en",
          "@value": "Software author is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software authorship information in the maDMP by checking whether at least one author is specified for each software entity."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-007"
        },
        "abbreviation": {
          "@value": "software.author.co.1-M"
        },
        "keyword": [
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.author.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }


----

.. _software.contributor.co.1:

Metric S8: Software contributor is declared in the maDMP
--------------------------------------------------------

:Metric ID: software.contributor.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.contributor.co.1
:Dimension: Completeness

Title
^^^^^

Software contributor is declared in the maDMP

Narrative
^^^^^^^^^

Evaluates the completeness of software contribution information in the maDMP by checking whether at least one contributor is specified for each software entity.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether software entities included in the maDMP are associated with at least one declared contributor, supporting recognition and attribution of the individuals or organisations who have contributed to the software's development, maintenance or other activities.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each software entry in the `dataset` array, identified by `"type": "software"`, contains at least one contributor entry in the `contributor` field. The contributor entry must be represented by a non-empty object containing at least one non-empty identifying value.

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one software entry identified as software does not contain the `contributor` field, or the field does not contain at least one non-empty contributor object.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

No software entities are declared in the maDMP.

Tests
^^^^^

- :ref:`Test S8: Check software contributor is declared <software-test-8>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.contributor.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.contributor.co.1",
        "title": {
          "@language": "en",
          "@value": "Software contributor is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software contribution information in the maDMP by checking whether at least one contributor is specified for each software entity."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-008"
        },
        "abbreviation": {
          "@value": "software.contributor.co.1-M"
        },
        "keyword": [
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.contributor.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }


----

.. _software.contributor.role.co.1:

Metric S9: Software contributor role is declared in the maDMP
-------------------------------------------------------------

:Metric ID: software.contributor.role.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.contributor.role.co.1
:Dimension: Completeness

Title
^^^^^

Software contributor role is declared in the maDMP

Narrative
^^^^^^^^^

Evaluates the completeness of software contribution attribution information in the maDMP by checking whether at least one role is specified for each declared software contributor.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether the roles performed by contributors to software entities are explicitly documented, supporting transparent attribution of responsibilities and recognition of the different types of contributions made throughout the software lifecycle.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each declared contributor associated with a software entity has at least one non-empty role value specified in the `contributor.role` field.

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one contributor associated with a software entity has no role specified, or all role values are empty or invalid.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

The metric is not applicable if no software entities are declared in the maDMP or if no contributors are declared for the software entities.

Tests
^^^^^

- :ref:`Test S9: Check software contributor role is declared <software-test-9>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.contributor.role.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.contributor.role.co.1",
        "title": {
          "@language": "en",
          "@value": "Software contributor role is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software contribution attribution information in the maDMP by checking whether at least one role is specified for each declared software contributor."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-009"
        },
        "abbreviation": {
          "@value": "software.contributor.role.co.1-M"
        },
        "keyword": [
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.contributor.role.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }


----

.. _software.license.co.1:

Metric S10: Software license is declared in the maDMP
-----------------------------------------------------

:Metric ID: software.license.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.license.co.1
:Dimension: Completeness
:See also: :ref:`Software Dataset Has a Standardised Machine-Readable License <soft.lice.comp.1>`


Title
^^^^^

Software license is declared in the maDMP

Narrative
^^^^^^^^^

Evaluates the completeness of software licensing information in the maDMP by checking whether at least one license is declared for each software entity and whether the declared license is recognised as a software license.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether each software entity included in the maDMP is associated with at least one explicitly declared and recognised software license, supporting the understanding of the legal conditions under which the software can be accessed, used, modified and redistributed.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each software entity contains at least one non-empty license URL in the `license` field. All declared licenses must be identifiable in the SPDX License List and included in the set of licenses accepted for software.

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one software entry identified as software does not contain a `license` field, contains no non-empty license URL, or declares a license that is not recognised as a software license according to the SPDX License List.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

No software entities are declared in the maDMP.

Tests
^^^^^

- :ref:`Test S10: Check software license is declared and recognised <software-test-10>`
- See also :ref:`Test 59: Check license_ref against SPDX for software datasets <dmp-test-59>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.license.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.license.co.1",
        "title": {
          "@language": "en",
          "@value": "Software license is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software licensing information in the maDMP by checking whether at least one license is declared for each software entity and whether the declared license is recognised as a software license."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-010"
        },
        "abbreviation": {
          "@value": "software.license.co.1-M"
        },
        "keyword": [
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
            "@value": "license identification"
          },
          {
            "@language": "en",
            "@value": "SPDX"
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.license.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }


----

.. _software.swhid.co.1:

Metric S11: Software Heritage identifier (SWHID) is declared in the maDMP
-------------------------------------------------------------------------

:Metric ID: software.swhid.co.1
:Persistent URI: https://w3id.org/dmp/evaluation/metric/software.swhid.co.1
:Dimension: Completeness

Title
^^^^^

Software Heritage identifier (SWHID) is declared in the maDMP

Narrative
^^^^^^^^^

Evaluates the completeness of software identification information in the maDMP by checking whether at least one Software Heritage persistent identifier (SWHID) is declared for each software entity.

Intended Outcome
^^^^^^^^^^^^^^^^

Determine whether each software entity included in the maDMP is associated with at least one Software Heritage persistent identifier (SWHID), supporting the persistent identification, traceability and long-term preservation of its source code.

Applies To
^^^^^^^^^^

Machine-actionable Data Management Plan (maDMP) in JSON format, following the OSTrails Software Extension.

Success Criterion
^^^^^^^^^^^^^^^^^

Each software entry in the `dataset` array, identified by `"type": "software"`, contains at least one related identifier entry corresponding to a non-empty and validly formatted Software Heritage identifier (SWHID).

Failure Criterion
^^^^^^^^^^^^^^^^^

At least one software entry identified as software does not contain a `related_identifier` field with at least one SWHID, or the declared SWHID is empty or does not comply with the expected SWHID format.

Not Applicable Criterion
^^^^^^^^^^^^^^^^^^^^^^^^

No software entities are declared in the maDMP.

Tests
^^^^^

- :ref:`Test S11: Check Software Heritage identifier (SWHID) is declared <software-test-11>`

JSON-LD
^^^^^^^

.. toggle::

   .. code-block:: json

      {
        "@context": "https://w3id.org/ftr/context",
        "@id": "https://w3id.org/dmp/evaluation/metric/software.swhid.co.1",
        "@type": "dqv:Metric",
        "identifier": "https://w3id.org/dmp/evaluation/metric/software.swhid.co.1",
        "title": {
          "@language": "en",
          "@value": "Software Heritage identifier (SWHID) is declared in the maDMP"
        },
        "description": {
          "@language": "en",
          "@value": "Evaluates the completeness of software identification information in the maDMP by checking whether at least one Software Heritage persistent identifier (SWHID) is declared for each software entity."
        },
        "license": {
          "@id": "http://creativecommons.org/licenses/by/4.0/"
        },
        "dcterms:publisher": {
          "@id": "https://ostrails.eu"
        },
        "hasImplementation": {
          "@id": "https://w3id.org/dmp/evaluation/test/T-SF-011"
        },
        "abbreviation": {
          "@value": "software.swhid.co.1-M"
        },
        "keyword": [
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
        "landingPage": {
          "@id": "https://w3id.org/dmp/evaluation/metric/software.swhid.co.1"
        },
        "version": {
          "@value": "0.0.1"
        },
        "inDimension": {
          "@value": "Completeness"
        },
        "isApplicableFor": {
          "@id": "https://schema.org/Dataset"
        },
        "status": {
          "@language": "en",
          "@value": "Ready"
        }
      }
