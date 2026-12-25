<h1>Power BI Data Modeling</h1>

<p>Refactored a complex Power BI semantic model of <strong>23 disconnected, messy tables</strong> into an optimized <strong>Star Schema</strong>. This project demonstrates end-to-end dimensional modeling, data cleaning, and semantic layer best practices to ensure accurate reporting and fast query performance.</p>

<h2>Data Architecture (Star Schema)</h2>
<img src="Screenshot_Star_Schema.png" alt="Star Schema Data Model" width="100%">
<ul>
  <li><strong>Fact Table (<code>fact_</code>):</strong> <code>fact_sales</code> (transactional order-line metrics connected via single-direction <code>1:*</code> relationships).</li>
  <li><strong>Dimension Tables (<code>dim_</code>):</strong> <code>dim_customers</code>, <code>dim_products</code>, <code>dim_date</code> <em>(add any other dimensions you used)</em>.</li>
</ul>

<h2>Key Modeling &amp; ETL Steps</h2>
<ul>
  <li><strong>Data Cleaning (Power Query):</strong> Removed redundant columns, standardized <code>snake_case</code> naming (<code>dim_</code>, <code>fact_</code>, <code>_key</code>), and used Left Outer Joins while validating for duplicate keys.</li>
  <li><strong>Schema Optimization:</strong> Eliminated bi-directional and many-to-many relationships, defined clear table granularity, and hid foreign keys in Report View.</li>
  <li><strong>Governance:</strong> Configured Row-Level Security (RLS) and validated all totals against the raw source data.</li>
</ul>

<h2>Tools &amp; Skills</h2>
<ul>
  <li><strong>Tools:</strong> Power BI Desktop, Power Query (M), DAX</li>
  <li><strong>Skills:</strong> Star Schema Design, Dimensional Modeling, ETL, Data Granularity, Row-Level Security (RLS)</li>
</ul>

<h2>Credits</h2>
<p>Built following the <strong>Data with Baraa</strong> Power BI Data Modeling course.</p>
