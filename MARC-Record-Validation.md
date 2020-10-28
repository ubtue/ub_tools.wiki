Records validation is carried out by our _validate_harvested_records_ tool.  The rules that are used are stored in the ub_tools.metadata_presence_tracer table.
We differentiate between two flavours of records: regular articles and review articles.  Rules for regular articles also apply to review article records unless there is a specific rule for review articles.
Rules either apply to an entire MARC field or a subfield of a MARC field.
Rules can be specific to a particular serial or generic applying to all serials.