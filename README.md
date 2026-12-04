# Krishna Tangudu

**Cloud Data, AI & Analytics Architect at Agilent Technologies · Snowflake Squad 2026 · SAP HANA Distinguished Engineer**

I build enterprise data platforms and share the lessons that help other engineers build them better. My work spans Snowflake architecture, performance, governance and integration, with a growing focus on Cortex Agents and preserving business meaning as data moves between platforms.

Recognized as an **SAP HANA Distinguished Engineer in 2014**, a **two-time SCN SAP HANA Topic Leader**, and a **Snowflake Squad member in 2026**, I bring a longstanding commitment to technical community contribution. Today, I continue that work through public Snowflake projects, practical articles, agent evaluations and mentoring.

My SAP HANA experience also informs the questions I explore on Snowflake: how to preserve business definitions during modernization, validate generated SQL and make data products trustworthy. My approach is consistent: **build, test, explain and help others learn.**

[LinkedIn](https://www.linkedin.com/in/krishna-tangudu-1a961319/) · [DEV articles](https://dev.to/swaroop_krishna_e2f4b83b2) · [Data Platform Field Notes](https://www.linkedin.com/newsletters/data-platform-field-notes-7465407764811452416/) · [Snowflake Community](https://snowflake.discourse.group/u/krishna_tangudu/summary)

## Community recognition

- **Snowflake Squad — 2026:** [Official Snowflake badge](https://developerbadges.snowflake.com/5c0df258-d1b8-4814-af86-1cce7d7e2bdc), issued September 3, 2026.
- **SAP HANA Distinguished Engineer — March 2014:** [SAP Community announcement](https://community.sap.com/t5/technology-blog-posts-by-members/krishna-tangudu-hana-distinguished-engineer-and-poet/ba-p/13073641).
- **SCN Topic Leader — SAP HANA, twice:** [2011–2012 announcement](https://community.sap.com/t5/welcome-corner-blog-posts/announcing-the-scn-topic-leaders-2011-2012/ba-p/12942399) and [2013–2014 announcement](https://community.sap.com/t5/welcome-corner-blog-posts/recognizing-the-scn-topic-leaders-for-2013-2014/ba-p/13099614). Listed under SAP HANA and In-Memory Computing as `krishna.tangudu2` and `krishna.tangudu`, respectively.
- **SCN Active Contributor GOLD — May 2012:** Recognition for contributions to SAP Community Network.

## Community Contributions

- **Technical writing:** [29 published articles on DEV](https://dev.to/swaroop_krishna_e2f4b83b2) on Snowflake, AI agents, data engineering and platform interoperability, sharing implementation lessons, tradeoffs and failure modes. Count verified December 3, 2026; unpublished drafts are excluded.
- **Data Platform Field Notes:** [8 newsletter editions](https://www.linkedin.com/newsletters/data-platform-field-notes-7465407764811452416/) and **860 subscribers** as of November 8, 2026.
- **Community answers:** My [SAP Community archive](https://community.sap.com/t5/user/viewprofilepage/user-id/182302) records contributions dating back to 2010: **1,489 posts, 143 solutions and 385 likes received**, checked November 9, 2026. These totals include discussions and answers, not just articles; the migrated profile is displayed as `former_member182302`.
- **Speaking and event organization:** Organizer and speaker at SAP Inside Track Chennai 2014; awarded **Top Speaker (1st Prize)** at both Chennai (July 2014) and Hyderabad (September 2014). [Chennai event account](https://community.sap.com/t5/technology-blog-posts-by-members/sap-inside-track-chennai-2014-from-an-scn-fan-perspective/ba-p/13107742).
- **Nvolve mentoring:** Contributed as a volunteer mentor with Nvolve, supporting its work to help women pursue STEM careers.
- **Technical mentoring:** Knowledge-sharing sessions and guidance for data engineers and SAP HANA practitioners, alongside mentoring within engineering teams.

## Snowflake projects and practical lessons

### Reusable code and walkthroughs

| Project | Problem addressed and contribution |
| --- | --- |
| [Snowflake Multi-Agent Admin Assistant](https://github.com/LALITHASWAROOPK/agent_snowflake_admin) | Makes account administration, cost analysis and security/governance accessible through Cortex-based agents. Includes setup SQL, semantic views and GitHub Copilot/MCP integration guidance. |
| [Snowflake Clone++](https://github.com/LALITHASWAROOPK/snowflake_cloning) | Addresses the work that follows a database clone: repointing references, recreating streams and managing RBAC. Includes procedures and a four-part technical series. |
| [Salesforce–Snowflake Zero-Copy](https://github.com/LALITHASWAROOPK/salesforce-snowflake-zero-copy) | Shares setup scripts and lessons from data sharing and federation, including V2 enrollment/OIDC, migration checks and the CDC limitations encountered. |
| [L2P — Logic to Product](https://github.com/LALITHASWAROOPK/L2P/tree/l2p-hackathon-build) | Demonstrates how Cortex Agents can turn retrieved business definitions into validated, versioned data products. Built for the October 2026 Intelligence at Work hackathon. |

### Hackathon highlight: preserving meaning, not just moving tables

**L2P** connects a Builder agent that retrieves definitions, creates a candidate and validates it with a Consumer agent that queries the released product through a semantic view. It uses Cortex Search, Cortex Analyst and synthetic HANA, Qlik and Spotfire definitions.

The key demonstration: a many-to-many join produced the expected number of output rows but inflated the sales total. **Contract checks caught the error and blocked release.** A correct candidate passed all eleven checks and was released with versioned evidence.

The repository includes the implementation, demo, architecture and evaluations, with preparation separated from event work. The recorded custom suite passed 19 runs across ten fixed synthetic cases; its scope and unresolved findings are documented alongside the results.

[Watch the demo and inspect the evidence](https://github.com/LALITHASWAROOPK/L2P/blob/l2p-hackathon-build/event/l2p/START-HERE.md) · [Read the case study](https://github.com/LALITHASWAROOPK/L2P/blob/l2p-hackathon-build/event/l2p/submission/L2P-CASE-STUDY.txt)

### Selected writing

These are starting points for readers who want to understand how I investigate problems and share usable lessons:

- **Performance and cost:** [Snowflake Warehouse Sizing: How a Resize Saved Us 11% in Daily Credits](https://dev.to/swaroop_krishna_e2f4b83b2/how-a-simple-warehouse-resize-saved-us-11-in-daily-credits-while-boosting-performance-2753).
- **Honest platform evaluation:** [Snowflake Adaptive Warehouses for ETL: Why We Reverted to Standard](https://dev.to/swaroop_krishna_e2f4b83b2/evaluating-adaptive-warehouses-for-etl-why-we-reverted-to-standard-239f).
- **Agent reliability:** [Snowflake AI Agent Evaluation: My Agent Was Wrong. So Was My Evaluation.](https://dev.to/swaroop_krishna_e2f4b83b2/my-snowflake-agent-was-wrong-so-was-my-evaluation-1b46).
- **Interoperability:** [Snowflake Meets Microsoft Fabric: When Zero-Copy and Mirroring Clash — Part 3](https://dev.to/swaroop_krishna_e2f4b83b2/when-zero-copy-and-mirroring-clash-an-iceberg-metadata-gotcha-part-3-de3).
- **Business meaning:** [SAP HANA Migration with Snowflake Cortex Agents: Recovering Business Logic — Part 1](https://dev.to/swaroop_krishna_e2f4b83b2/moving-data-is-easier-than-moving-knowledge-2co4).

<details>
<summary>Explore more technical articles and series</summary>


### Snowflake Performance, Cost & Architecture
- [Snowflake vs Databricks: Why Your Data Platform POC Needs Revalidation](https://dev.to/swaroop_krishna_e2f4b83b2/your-cloud-data-platform-poc-has-an-expiry-date-3nnd)
- [Snowflake Timezone Pitfalls: Why Shared Data Queries Return Different Results](https://dev.to/swaroop_krishna_e2f4b83b2/same-shared-data-different-answers-the-snowflake-timezone-trap-20gd)
- [Snowflake Adaptive Warehouses for ETL: Why We Reverted to Standard](https://dev.to/swaroop_krishna_e2f4b83b2/evaluating-adaptive-warehouses-for-etl-why-we-reverted-to-standard-239f)
- [Snowflake Warehouse Sizing: How a Resize Saved Us 11% in Daily Credits](https://dev.to/swaroop_krishna_e2f4b83b2/how-a-simple-warehouse-resize-saved-us-11-in-daily-credits-while-boosting-performance-2753)
- [Snowflake Iceberg Lakehouse: Our Journey from AWS Glue to Horizon Catalog](https://dev.to/swaroop_krishna_e2f4b83b2/iceberg-lakehouse-on-snowflake-journey-3ln4)
- [Snowflake Virtual Warehouses: Sizing, Auto-Suspend and Cost Control](https://dev.to/swaroop_krishna_e2f4b83b2/understanding-snowflake-virtual-warehouses-4p5l)
- [Snowflake Query Optimization: Join Elimination with RELY Constraints](https://dev.to/swaroop_krishna_e2f4b83b2/how-snowflakes-rely-constraint-supercharges-your-star-schema-queries-3n4f)

### Snowflake Zero-Copy Cloning & Administration
- [Snowflake Zero-Copy Cloning: Production Gotchas and Why We Built Clone++ — Part 1](https://dev.to/swaroop_krishna_e2f4b83b2/part-1-understanding-snowflake-cloning-and-why-we-need-clone-4flk)
- [Snowflake Zero-Copy Cloning: Fixing Database References and Recreating Streams — Part 2](https://dev.to/swaroop_krishna_e2f4b83b2/part-2-snowflake-clone-repointing-database-references-and-recreating-streams-3f60)
- [Snowflake Zero-Copy Cloning: Handling Permissions and RBAC — Part 3](https://dev.to/swaroop_krishna_e2f4b83b2/part-3-solving-permissions-and-rbac-in-cloned-databases-mo9)
- [Snowflake Zero-Copy Cloning: Parallelization and Recovery — Part 4](https://dev.to/swaroop_krishna_e2f4b83b2/part-4-parallelization-and-production-features-3b3d)

### Salesforce & Snowflake Integration
- [Salesforce to Snowflake, With Less Friction: Zero-Copy V2 in Practice](https://dev.to/swaroop_krishna_e2f4b83b2/salesforce-to-snowflake-with-less-friction-zero-copy-v2-in-practice-4435)
- [Snowflake–Salesforce Zero-Copy: Sharing Salesforce Data for Analytics — Part 1](https://dev.to/swaroop_krishna_e2f4b83b2/part-1-zero-copy-sharing-salesforce-snowflake-for-analytics-4f0j)
- [Snowflake–Salesforce Zero-Copy: Bringing Customer 360 Data to Sales Reps — Part 2](https://dev.to/swaroop_krishna_e2f4b83b2/part-2-reverse-zero-copy-activating-customer-360-in-salesforce-3c2b)

### AI & Snowflake Agents
- [Snowflake Decision for AI Agents: Checking What the Agent Reviewed](https://dev.to/swaroop_krishna_e2f4b83b2/i-added-snowflake-decision-to-my-agent-then-i-checked-what-it-reviewed-gc1)
- [Snowflake AI Agent Evaluation: My Agent Was Wrong. So Was My Evaluation.](https://dev.to/swaroop_krishna_e2f4b83b2/my-snowflake-agent-was-wrong-so-was-my-evaluation-1b46)
- [AI Data Agents and Semantic Layers: Why Natural Language Isn’t Enough — Part 2](https://dev.to/swaroop_krishna_e2f4b83b2/natural-language-is-the-interface-not-the-semantic-layer-ce9)
- [AI-Powered Snowflake Administration: Adding a Security and Governance Agent — Part 3](https://dev.to/swaroop_krishna_e2f4b83b2/from-optimization-to-protection-adding-a-security-and-governance-agent-to-your-snowflake-369f)
- [AI-Powered Snowflake Administration: Build an Agent with Cortex and GitHub Copilot — Part 1](https://dev.to/swaroop_krishna_e2f4b83b2/ask-your-snowflake-account-anything-build-an-ai-admin-agent-with-cortex-github-copilot-1mk6)
- [AI-Powered Snowflake Administration: From One Agent to a Multi-Agent Team — Part 2](https://dev.to/swaroop_krishna_e2f4b83b2/from-one-agent-to-many-building-a-multi-agent-team-for-snowflake-administration-part-2-379d)

### Microsoft Fabric & Power BI
- [Setting up Snowflake–Power BI Connectivity with Azure AD SSO and Auto-Provisioning](https://dev.to/swaroop_krishna_e2f4b83b2/setting-up-snowflake-power-bi-connectivity-with-azure-ad-sso-and-auto-provisioning-1gda)
- [Snowflake Meets Microsoft Fabric: Iceberg Mirroring Gotchas — Part 1](https://dev.to/swaroop_krishna_e2f4b83b2/what-i-learned-running-snowflake-iceberg-mirroring-in-microsoft-fabric-and-debugging-real-1151)
- [Snowflake Meets Microsoft Fabric: What We Tried and What Support Confirmed — Part 2](https://dev.to/swaroop_krishna_e2f4b83b2/snowflake-iceberg-fabric-what-we-tried-what-support-confirmed-and-what-comes-next-ie0)
- [Snowflake Meets Microsoft Fabric: When Zero-Copy and Mirroring Clash — Part 3](https://dev.to/swaroop_krishna_e2f4b83b2/when-zero-copy-and-mirroring-clash-an-iceberg-metadata-gotcha-part-3-de3)
- [Snowflake Meets Microsoft Fabric: The Replication Worked. The Cutover Didn’t. — Part 4](https://dev.to/swaroop_krishna_e2f4b83b2/the-replication-worked-the-cutover-didnt-snowflake-to-fabric-part-4-353d)
- [Snowflake Meets Microsoft Fabric: Another Shortcut Didn’t Move the Data. So We Did. — Part 5](https://dev.to/swaroop_krishna_e2f4b83b2/another-shortcut-didnt-move-the-data-so-we-did-snowflake-to-fabric-part-5-1nko)
- [Snowflake Meets Microsoft Fabric: Two Routes Worked. The Read Costs Changed My View. — Part 6](https://dev.to/swaroop_krishna_e2f4b83b2/snowflake-to-fabric-two-routes-worked-the-read-costs-changed-my-view-part-6-21jc)

### Preserving Business Meaning During Modernization
- [SAP HANA Migration: Understanding Business Logic with AI Data Agents](https://dev.to/swaroop_krishna_e2f4b83b2/leaving-sap-hana-understand-what-youre-taking-with-you-5h70)
- [SAP HANA Migration with Snowflake Cortex Agents: Recovering Business Logic — Part 1](https://dev.to/swaroop_krishna_e2f4b83b2/moving-data-is-easier-than-moving-knowledge-2co4)

### SAP HANA Technical Content (SAP Community / SCN)

#### SAP HANA Modelling & SQL Scripting
- [SAP HANA: Using "Dynamic Join" in Calculation View (Graphical)](https://blogs.sap.com/?p=99974)
- [SAP HANA: Handling Dynamic Select Column List and Multiple values in input parameter](https://blogs.sap.com/?p=99089)
- [Using Multiple Values in Input parameter for filtering in Graphical Calculation View](https://blogs.sap.com/?p=99677)
- [SAP HANA: Workaround for using Commit & Rollback in exception handling block of a Stored Procedure](https://blogs.sap.com/?p=99553)
- [SAP HANA: Replicating Data into SAP HANA using HDBSQL](https://blogs.sap.com/?p=98876)

#### Predictive Analytics & Machine Learning on HANA
- [SAP HANA: My experiences on using Predictive Analysis Toolset with HANA (PAL)](https://blogs.sap.com/?p=64845)
- [SAP HANA: My Experiences with SAP Business Objects Predictive Analysis tool](https://community.sap.com/t5/user/viewprofilepage/user-id/182302)

</details>

## Professional background

I am a **Cloud Data, AI & Analytics Architect at Agilent Technologies**, based in the San Francisco Bay Area, with earlier SAP BI and HANA roles at Infosys and Tech Mahindra. My experience connects enterprise implementation with community education: cloud data architecture, SAP modernization, Snowflake governance and optimization, Iceberg interoperability, and AI-assisted data discovery.

**Education:** Master's in Business Analytics, California State University, East Bay.  
**Certifications:** SnowPro Core; four SAP certifications covering HANA 1.0, BO 4.0, BODS 3.x and BI 7.0.

## Employer awards and delivery recognition

| **Date** | **Honor or award** | **Issuer** | **Contribution recognized** |
| --- | --- | --- | --- |
| Aug 2019 | **GIS One Agilent Award** | Agilent Technologies | Individual Contribution at Enterprise Analytics Team |
| Mar 2019 | **ACG Unit Award — SSD/LED headquarters and ADS** | Agilent Technologies | Crosslab Service Analytics |
| Mar 2019 | **ACG Group Award — Sales SAPKJ** | Agilent Technologies | Distributor Order Reporting Process Simplification |
| Mar 2019 | **GIO Special Unit Award — Global Operations Team** | Agilent Technologies | AcoE High Performance Analytics |
| Aug 2015 | **INSTA Award** | Infosys | Contributions and dedication to UOV deliverables, plus HANA technical support for other accounts and proposals |
| Apr 2015 | **Tech Champion** | Infosys | Project execution and SAP HANA articles during Q3FY15 |
| Jan 2015 | **Key Contributor** | Infosys | Project execution and SAP HANA articles during Q2FY15 |
| May 2012 | **Pat On the Back (POB)** | Mahindra Satyam | Work for Nestlé |
| Apr 2012 | **Associate of the Month** | Mahindra Satyam | SCN community contributions and representing the Mahindra Satyam SAP BI practice |

## Connect and collaborate

I'm interested in sharing implementation experiences, contributing technical walkthroughs, speaking about data-platform lessons and helping others build reliable systems on Snowflake.

[Connect on LinkedIn](https://www.linkedin.com/in/krishna-tangudu-1a961319/) · [Read the newsletter](https://www.linkedin.com/newsletters/data-platform-field-notes-7465407764811452416/) · [Explore my repositories](https://github.com/LALITHASWAROOPK)

