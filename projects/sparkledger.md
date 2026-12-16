# SparkLedger

SparkLedger is a collaborative project on machine learning model traceability. It explores how to connect a trained model to the data and execution that produced it, then check whether an artifact has changed.

## Model traceability

A model artifact can be checked against a SHA-256 fingerprint recorded at a known point in the workflow. The traceability record connects that fingerprint to the execution and its inputs. A later verification recomputes the fingerprint and compares it with the recorded value.

```mermaid
flowchart LR
    A[Input data] --> B[Training execution]
    B --> C[Model artifact]
    A --> D[Traceability record]
    B --> D
    C --> E[SHA-256 fingerprint]
    E --> D
    C --> F[Later verification]
    D --> F
```

This conceptual diagram illustrates the project’s approach for portfolio readers.

## Team and contributions

The audited Git history credits **Hicham** and **Oumayma Belgharib**. Attribution of Salma ES-SAID’s individual technical contributions is pending confirmation from the project records or team.

[Back to Salma ES-SAID’s GitHub profile](https://github.com/salmaessaid)
