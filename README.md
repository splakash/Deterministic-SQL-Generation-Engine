# Deterministic-SQL-Generation-Engine
An SQL generation engine that converts structured JSON query contracts into optimized, deterministic and database-compatible SQL without relying on an LLM to write SQL queries.
<h1>1. Overview</h1>
<ul>
<li>Modern analytics applications often use Large Language Models (LLMs) to convert natural-language questions into SQL queries.
</li>
<h2>Although this approach makes querying databases easier, it introduces several challenges:
</h2>
<li>LLMs can generate invalid SQL by referencing non-existent tables or columns.</li>

<li>The same question can produce different SQL queries across multiple requests.</li>

<li>Complex business calculations, joins and aggregations can be incorrectly implemented.</li>

<li>Every LLM request introduces additional API costs and network latency.</li>

<li>Directly executing generated SQL without proper validation can introduce security risks.
</li>
<li>This project addresses these challenges by introducing a Deterministic SQL Generation Engine built using Java.
</li>
<li>Instead of allowing an LLM to generate SQL directly, the system accepts a structured JSON query contract and converts it into SQL using a predefined semantic model.
</li>
<li>The generated SQL follows predefined database relationships, metric definitions, dimensions and business rules.
</li>
<li>The objective is to make SQL generation predictable, fast, secure and independent of LLM-based SQL generation.
</li></ul>
<h1>2. What Are We Building?</h1>

We are building a reusable Java application that acts as a bridge between structured business requirements and database queries.

The application receives two primary inputs:

Semantic Model: Defines the available database tables, relationships, metrics and dimensions.

Query Contract: Defines what information needs to be retrieved, including metrics, filters, grouping and comparisons.

Based on these inputs, the engine automatically:

Validates the requested metrics and dimensions.

Identifies the database tables containing the required information.

Resolves relationships between tables.

Generates the required JOIN conditions.

Applies global and metric-specific filters.

Generates aggregations and conditional calculations.

Handles comparisons and grand totals.

Produces SQL for supported database dialects.

The same query contract can generate SQL for different database engines without rewriting the business logic.
