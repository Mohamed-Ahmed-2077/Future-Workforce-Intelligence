# Refreshing the Power BI report

The [report](../dashboard/future-workforce-intelligence.pbix) retains its original saved data and local Power Query paths. To view the report, open the PBIX in Power BI Desktop. To refresh from the 19 CSV files in this repository, save a working copy of the PBIX and update its sources.

1. Open **Transform data**. In **Manage Parameters**, add a text parameter named `DataRoot` containing the absolute path to the local `data` folder, with no trailing slash. For example, use `C:\Projects\Future-Workforce-Intelligence\data`.
2. For each query below, open **Advanced Editor**. Change only the `File.Contents(...)` expression to the matching expression in the table. Keep the surrounding `Csv.Document` options and all transformation steps.
3. Choose **Close & Apply** and refresh. Check that the workforce overview shows 1,470 records and 237 departures with no filters applied. If you move the repository later, only the parameter needs updating.

The query named `BIMM` refers to the IBM HR source, originally named `WA_Fn-UseC_-HR-Employee-Attrition.csv`. The copy here is `IBM.csv`.

| Query | Local CSV | Power Query M expression |
| --- | --- | --- |
| `BIMM` | [data/ibm/IBM.csv](../data/ibm/IBM.csv) | `File.Contents(DataRoot & "\ibm\IBM.csv")` |
| `bridge_occupation_mapping` | [data/mappings/bridge_occupation_mapping.csv](../data/mappings/bridge_occupation_mapping.csv) | `File.Contents(DataRoot & "\mappings\bridge_occupation_mapping.csv")` |
| `bridge_skill_mapping` | [data/mappings/bridge_skill_mapping.csv](../data/mappings/bridge_skill_mapping.csv) | `File.Contents(DataRoot & "\mappings\bridge_skill_mapping.csv")` |
| `dim_element` | [data/onet/dim_element.csv](../data/onet/dim_element.csv) | `File.Contents(DataRoot & "\onet\dim_element.csv")` |
| `dim_ibm_role` | [data/mappings/dim_ibm_role.csv](../data/mappings/dim_ibm_role.csv) | `File.Contents(DataRoot & "\mappings\dim_ibm_role.csv")` |
| `dim_occupation` | [data/onet/dim_occupation.csv](../data/onet/dim_occupation.csv) | `File.Contents(DataRoot & "\onet\dim_occupation.csv")` |
| `dim_wef_industry` | [data/wef/dim_wef_industry.csv](../data/wef/dim_wef_industry.csv) | `File.Contents(DataRoot & "\wef\dim_wef_industry.csv")` |
| `dim_wef_job` | [data/wef/dim_wef_job.csv](../data/wef/dim_wef_job.csv) | `File.Contents(DataRoot & "\wef\dim_wef_job.csv")` |
| `dim_wef_skill` | [data/wef/dim_wef_skill.csv](../data/wef/dim_wef_skill.csv) | `File.Contents(DataRoot & "\wef\dim_wef_skill.csv")` |
| `dim_wef_trend` | [data/wef/dim_wef_trend.csv](../data/wef/dim_wef_trend.csv) | `File.Contents(DataRoot & "\wef\dim_wef_trend.csv")` |
| `fact_occupation_element` | [data/onet/fact_occupation_element.csv](../data/onet/fact_occupation_element.csv) | `File.Contents(DataRoot & "\onet\fact_occupation_element.csv")` |
| `fact_occupation_technology` | [data/onet/fact_occupation_technology.csv](../data/onet/fact_occupation_technology.csv) | `File.Contents(DataRoot & "\onet\fact_occupation_technology.csv")` |
| `fact_related_occupations` | [data/onet/fact_related_occupations.csv](../data/onet/fact_related_occupations.csv) | `File.Contents(DataRoot & "\onet\fact_related_occupations.csv")` |
| `fact_role_skill` | [data/mappings/fact_role_skill.csv](../data/mappings/fact_role_skill.csv) | `File.Contents(DataRoot & "\mappings\fact_role_skill.csv")` |
| `fact_tasks` | [data/onet/fact_tasks.csv](../data/onet/fact_tasks.csv) | `File.Contents(DataRoot & "\onet\fact_tasks.csv")` |
| `fact_wef_disruption` | [data/wef/fact_wef_disruption.csv](../data/wef/fact_wef_disruption.csv) | `File.Contents(DataRoot & "\wef\fact_wef_disruption.csv")` |
| `fact_wef_skill_industry` | [data/wef/fact_wef_skill_industry.csv](../data/wef/fact_wef_skill_industry.csv) | `File.Contents(DataRoot & "\wef\fact_wef_skill_industry.csv")` |
| `wef_kpi` | [data/wef/wef_kpi.csv](../data/wef/wef_kpi.csv) | `File.Contents(DataRoot & "\wef\wef_kpi.csv")` |
| `wef_reskilling` | [data/wef/wef_reskilling.csv](../data/wef/wef_reskilling.csv) | `File.Contents(DataRoot & "\wef\wef_reskilling.csv")` |
