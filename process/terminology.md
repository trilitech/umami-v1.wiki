# Nomadic Labs - Umami Wallet

# Terminology

## Introduction

This document is similar to a **Glossary** in that it contains definitions, however it is slightly distinguished in the sense that it focuses on important distinctions.

The goal is to promote a compatible vocabulary across the team.

### Purpose

The goals of the Terminology Document are:

 * to ensure that the team communicates effictively
 * to facilitate the adhesion to standards
 * to inform members of key process concepts

### Scope

The terms defined or contextualized herein are done so as they relate or apply within the Umami team and related projects.

### Composition

This Document is more than an glossary, in that it defines terms as well as contextualizes and distinguishes them in order to impart concepts that are important in following process.

## Terms

### Definitions

#### Accountability

See [Responsibility vs Accountability](#Responsibility-vs-Accountability)

#### Actual

See [Actual-vs-Risk](#Actual-vs-Risk)

#### BAU (Business-as-Usual)

See [Project-vs-Program-vs-BAU](#Project-vs-Program-vs-BAU)

#### Bug

See [Incident-vs-Bug](#Incident-vs-Bug)

#### Change

A task in which there is a possible impact on the live production environment or its related assets.

#### Checklist

A collection of questions, hints or indicators to assist a member to ensure one aspect of a task or decision is not overlooked.

#### Development

See [Development-vs-Operations](#Development-vs-Operations)

#### Environment

A server or set of server instances that constitute a complete set to run a service; a team usually maintains 3 environments for a product: (i) dev, for ongoing development; (ii) QA/Stage, for testing in a near-production setting; (iii) Prod, for the actual live system for users.

#### Guideline

A suggested means of completing a goal, which is generally understood as a proper approach whilst it may not be the only appropriate means; i.e. the guideline is not mandatory, and a level of discretion is afforded to the repsonsible party.

#### Incident

See [Incident-vs-Bug](#Incident-vs-Bug)

#### Infrastructure

Usually server, or set thereof, upon which an API service is to be maintained.

#### Issue

A question, bug, problem, change or feature request; a basis on which a task may to be assigned to address.

#### Operations

See [Development-vs-Operations](#Development-vs-Operations)

#### Post-Mortem

A review of a past event; usu. with the goal to ensure the right lessons are learnt.

#### Procedure

A series of steps that are to be followed by a responsible party (usu. the assignee) in order to achieve a goal.

#### Product

A release or service that is used by external users that have quality expectations. When discussing Product, other aspects are generally included in the context, such as: marketing, compliance, support, etc.

#### Program

See [Project-vs-Program-vs-BAU](#Project-vs-Program-vs-BAU)

#### Project

See [Project-vs-Program-vs-BAU](#Project-vs-Program-vs-BAU)

#### Process

A collection of rules, standards, procedures and guidelines adopted by a team in order to achieve a goal or to maintain a service.

#### Quality

Quality, in the context of the product's live environment, is in 3 parts:

1. Secure: users' and company' assets are secure
2. Stable: system is stable and reliable
3. Usable: system is easy-to-use and performs well

Please note that the order as listed is intentional; i.e. stability can be sacrificed for security (and so on down) if need be.

#### Responsibility

See [Responsibility vs Accountability](#Responsibility-vs-Accountability)

#### Risk

See [Actual-vs-Risk](#Actual-vs-Risk)

#### Rule

A direction composed of conditions and prescription; if a member in the performance of a task meets said conditions, he/she is obligated to adhere to the prescribed steps, which may be both prohibitive or mandatory.

#### Service

A system that is event-driven by customer (user) demand/queries; e.g. a live API.

#### Severity

See [Severity-vs-Urgency](#Severity-vs-Urgency)

#### Support

A process for addressing user queries or issues.

#### Urgency

See [Severity-vs-Urgency](#Severity-vs-Urgency)

#### Validation

See [Verification-vs-Validation](#Verification-vs-Validation)

#### Verification

See [Verification-vs-Validation](#Verification-vs-Validation)

### Distinctions

#### Development vs Operations

   * Development: activities that involve all efforts that go towards the end goal of producing a product fit for production (e.g. implementation, planning, testing)
   * Operations: activities that involve all efforts that go towards either maintaining the environments (either development or production) or to support active users (e.g. support, deployments, production infrastructure changes)

#### Project vs Program vs BAU

   * Project: a planned entreprise that has a defined scope and start date, with an intended goal and projected completion date
   * Program: a superset of Project development efforts combined with BAU streams that share a common goal; usu. a Product
   * BAU: Work that achieves Program goals that is continuous

#### Incident vs Bug

   * Bug: an instance of unintended behavior or appearance within (usu. the latest version) of a system
   * Incident: an instance of either (i) an interruption of the product's service; or (ii) discovery of a severe and urgent bug or risk, which affects, or risks imminently affecting, product quality and/or stability

#### Severity vs Urgency

   * Severity: is a qualitative measure of the extent of impact, or risk thereof, to the product's goals; a severe matter is usually one that adversely affects product quality and/or esp. live active users
   * Urgency: is of a time-sensitive nature (i.e. cannot wait until the next planned release); an urgent matter implies having no temporary fixes which may delay the issue

#### Actual vs Risk

   * Actual: a state-of-affairs that is demonstrably an ongoing reality or is (unless actively averted) an eventual occurence
   * Risk: a state-of-affairs that allows for a possibiltity or suspicion of an adverse occurence; risk is measured along two axes: (i) probability and (ii) severity; i.e. a high risk is both of high probability and of high severity

#### Responsibility vs Accountability

   * Responsibility: a member's answerability for seeing an assigned task to its completion
   * Accountability: a member's answerability for making a decision, an approval or an assignment; including the obligation to follow up on tasks; also includes answerability for effectiveness of policies

#### Verification vs Validation

   * Verification: to ensure that the identified goals are met
   * Validation: to ensure that the purpose behind the goals are met

