# Suggested Tools

Open source tools that work well with the hackathon server (HAPI FHIR, Orthanc and DICOMweb) and the HL7 v2 side of
radiology. All of them are free. Use synthetic data only, like everything else on the server.

For DICOM libraries (pydicom, pynetdicom, dcmtk, dcm4che) see [DICOM Resources](dicom-resources.md).

## HL7 v2

### [python-hl7](https://github.com/johnpaulett/python-hl7)
A simple, well tested Python library for parsing HL7 v2 messages into Python objects. It also has an MLLP client for
sending messages. `pip install hl7`. Docs: [python-hl7.readthedocs.io](https://python-hl7.readthedocs.io/)

### [hl7bridge](https://github.com/tlo1216/hl7bridge)
An HL7 v2, DICOM and FHIR toolkit for radiology. It runs an MLLP listener, explains a message field by field, sends
and replays messages, maps ADT, orders and results to FHIR Bundles, and can generate a full synthetic day of HL7
traffic to test against. `pip install hl7bridge`

## FHIR

### [HAPI FHIR](https://hapifhir.io/)
The server behind the hackathon FHIR endpoints. Its docs are the best reference for search parameters, paging and
what the server supports.

### [fhir.resources](https://github.com/nazrulworld/fhir.resources)
Python models for FHIR resources (R4B and R5), handy for building or checking resources before you POST them.

### [FHIR Validator](https://validator.fhir.org/)
Paste a resource and see whether it is valid FHIR before you send it to the server.

### [SMART on FHIR](https://docs.smarthealthit.org/)
Client libraries and docs for apps that launch from an EHR. The [SMART App Launcher](https://launch.smarthealthit.org/)
lets you test a launch without a real EHR.

### [Inferno](https://inferno.healthit.gov/)
Test kits that check a FHIR server or app against the US Core and SMART specs.

## EHR sandbox

### [WintEHR](https://github.com/ultraub/WintEHR)
A hackable, FHIR-native teaching EHR with Synthea patients: chart review, orders through pharmacy, CDS Hooks, results
and a DICOM viewer, all on a real HAPI FHIR server. Good for seeing how a whole workflow lands in FHIR, or as a
starting point for an EHR-facing project.

## Imaging

### [OHIF Viewer](https://github.com/OHIF/Viewers)
Web based DICOM viewer that works with DICOMweb, built on [Cornerstone](https://www.cornerstonejs.org/).

### [dicomweb-client](https://github.com/ImagingDataCommons/dicomweb-client)
Python client for DICOMweb (QIDO, WADO and STOW). An easy way to search and pull studies from the hackathon
DICOMweb endpoint.

### [highdicom](https://github.com/ImagingDataCommons/highdicom)
Python library for creating and reading DICOM Segmentations and Structured Reports. Useful if your project stores
AI results back as DICOM.

### [RSNA Anonymizer](https://github.com/RSNA/anonymizer)
RSNA's open source DICOM de-identification tool. Bonus points for thinking about de-identification in your project.

## AI

### [MONAI](https://github.com/Project-MONAI/MONAI)
PyTorch based framework for medical imaging AI, with pretrained models and MONAI Label for annotation.

See also [Generative AI](../apis/generative-ai.md) and [Other APIs/Standards](../apis/other-apis-and-standards.md).

## Testing APIs

### [Bruno](https://www.usebruno.com/)
Open source API client (like Postman) for trying FHIR and DICOMweb calls. Add your API key header once per collection.
