You can find the datasets used in the  _**MalNet: A binary-centric network-level profiling of IoT Malware, IMC 2022**_ and _**C2Miner: Tricking IoT Malware into Revealing Live Command & Control Servers**_ papers here.
## **Dataset of C2 servers**
These are C2 addresses found by CnCHunter and cross verified with VT and manually:
[D-C2s](https://github.com/user-attachments/files/16015859/D-C2s_AsiaCCS.csv)

_ASN, country and timestamp information is added._

## **Dataset of vulnerability Exploitations**
These are the samples with the list of vulnerabilities that they exploit:
[D-Exploits](https://github.com/adava/CnCHunter/files/9532469/D-Exploits.csv)

See the MalNet paper for the mapping between vulnerability numbers and their information.

## **Dataset of DDOS attacks**
This dataset has a summary of DDOS commands and attacks we saw being launched. 
[D-DDOS](https://github.com/adava/CnCHunter/files/9532558/D-DDOS.csv)

Due to privacy concerns, we removed the destination IP addresses.

## **Dataset of IoT malware MIPS 32b samples (D-Samples)**
Due to the dangerous nature of these samples, please contact the authors of MalNet paper and show your intent to obtain this dataset.

## **Dataset of Probing C2s (D-PC2)**
Due to large size of the dataset, we only provide a summary of the successful responses with their timestamp:
[D-PC2](https://github.com/adava/CnCHunter/files/9532633/D-PC2.csv)

## **Dataset of C2 fingerprints (see table 1 of AsiaCCS C2Miner paper)**
This dataset contains the fingerprints (based on Algorithm 2) for the C2 addresses of malware that we collected: 
[DFinger](https://github.com/user-attachments/files/16016031/fingerprints.csv)

Please contact the authors of MalNet paper to obtain the raw traffic dataset.