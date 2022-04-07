# Nomadic Labs - Umami Wallet

# Operations Handbook

## Introduction

### Overview

Operations (as opposed to Development work) draws significant effort and resources. This impacts how roadmaps and planning must occur.

The **Operations Handbook** defines Operations and presceribes how they are to be tracked and analyzed.

### Purpose

To capture what and how to keep track of Operations, so that it can aid in reporting, setting expectations with stakeholders and planning.

### Scope

This particular document applies to Umami--but it is written with the intention to become a model in part for other Programs/Products/Projects.

### Presumptions for the Reader

It is highly recommended that the reader be familiar with the terms as defined in the [Terminology](terminology.md).

## Context

### Distinctions and Relationships

The top level concept is the Product. The Product is managed in 2 major parts: (i) Development; and (ii) Operations.

```mermaid
graph TD
P[Product] --> D[Development];
P --> O[Operations];
D --> ProjA;
D --> ProjB;
O --> StreamA;
O --> StreamB;
```

This document focuses on the Operations side of the Product Management.

Operations is managed in sections termed **BAU Streams**.

A **BAU Stream** is a collection of efforts (usu. well defined) which is continous (usu. without a defined end).

## BAU Streams

BAU stands for **Business-As-Usual** (a.k.a. RTB: Run-The-Business or -Bank). At its simplest, it is about keeping the Product in a continously running state.

### Maintenance (Run-the-Business)

The first category of Operations is to maintain the Product's environment in a secure, stable and usable condition.

#### Support

To receive and respond to users' queries or issues.

#### Incident Management

To (i) detect and verifying outages and (ii) address said outages.

### Changes (Change-the-Business)

Also included in Operations is the category of Changes to the infrastructure, or the production environment.

#### Upgrades

Upgrades are required as changes to underlying components' development that forces (or otherwise compellingly recommends) the Product to evolve to stay compatible with said underlying component.

System Upgrades may be in response to internal (e.g. Tezos Protocol Upgrade) or external (e.g. 3rd party library upgrade) developments.

#### Improvements

Improvements to the infrastructure is sometimes called for for the purposes of improving either process or other operations.

#### Deployments

The act of bringing code out of development and into production involves a significant amount of coordination and execution.

### Management

Lastly, management takes effort and time that should be broadly accounted for.

#### Meetings

To align the team in all activities and decision making.

#### Planning

To set direction and strategy.

#### Vendor Watch

To stay informed of changes to 3rd party (or otherwise other projects to which the Product is dependent) components' developments.

> Note: this activity necessitates a Vendor List to be documented.

### Summary

```mermaid
graph TD
O[Operations] --> Maintenance;
Maintenance --> S[Support];
Maintenance --> IM[Incidents];
O --> U[Changes];
U --> CU[Component Upgrades];
U --> II[Improvements];
U --> Deployments;
O --> M[Management];
M --> VW[Vendor Watch];
M --> Meetings;
M --> Planning;
```

## Metrics

As a compromise between convenience and granularity of data points, we prescribe that in order to capture Operations actuals, that the following process be followed:

 * the manager to contact each member:
   * To collect a retrospective estimates of time spent on Incidents and Changes
 * the manager to compile the time actuals and calculate a percentage of time spent on Operations vs. Development
 * the manager to track this result for future trend analysis
