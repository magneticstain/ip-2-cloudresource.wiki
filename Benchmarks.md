# Summary

This document outlines the results of various benchmarks performed on IP2Cr in miscellaneous use cases. These will be updated from time-to-time as needed.

# Benchmarks 

## Version Tested

`v1.2.0`

## Testing Procedures

Latest version of `time` on each machine is run with the compiled binary of the specified test version.

## Test Machines

### Machine 1

| **Type (PC/Mac)** | PC |
| --- | --- |
| CPU | `AMD Ryzen 7 3700U` |
| Memory | `10 Gb` |
| OS | `Linux Mint 21.2 Cinnamon` |
| Number of Cloud Accounts | 3 |

### Machine 2

| **Type (PC/Mac)** | Mac |
| --- | --- |
| CPU | |
| Memory | |
| OS | |
| Number of Cloud Accounts | |

## Single AWS Account

### IP Fuzzing Enabled

#### Parameters

#### Results

| Machine | Runtime |
| ------- | ----------------- |
| Machine 1 | `0m1.263s` |
| Machine 2 | ` ms` |

### IP Fuzzing Disabled

#### Parameters

#### Results

| Machine | Runtime |
| ------- | ----------------- |
| Machine 1 | `0m1.195s` |
| Machine 2 | ` ms` |

### IP Fuzzing Disabled, Service Specified

#### Parameters

#### Results

| Machine | Runtime |
| ------- | ----------------- |
| Machine 1 | `0m1.132s` |
| Machine 2 | ` ms` |

## Multiple AWS Accounts (Org Search)

### IP Fuzzing Disabled

#### Parameters

#### Results

| Machine | Runtime |
| ------- | ----------------- |
| Machine 1 | `0m3.705s` |
| Machine 2 | ` ms` |

### IP Fuzzing Disabled, Service Specified

#### Parameters

#### Results

| Machine | Runtime |
| ------- | ----------------- |
| Machine 1 | `0m2.376s` |
| Machine 2 ||

### IP Fuzzing Disabled, Service Specified, AWS Orgs OU Specified

#### Parameters

#### Results

| Machine | Runtime |
| ------- | ----------------- |
| Machine 1 | `0m2.922s` |
| Machine 2 ||

### IP Fuzzing Disabled, Service Specified, AWS Orgs OU Specified, Network Mapping Enabled

#### Parameters

#### Results

| Machine | Runtime |
| ------- | ----------------- |
| Machine 1 | (EC2) `0m2.967s` , (ALB) `0m3.222s` |
| Machine 2 ||
