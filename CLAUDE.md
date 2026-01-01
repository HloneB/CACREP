# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CACREP Hunter is a data enrichment system for CACREP-accredited counseling program data. The system enriches program records (stored in JSONL format) with web-researched information including tuition, program details, contact info, and admission requirements.

## Commands

```bash
# Check enrichment status (shows enriched vs unenriched Illinois programs)
python enrich_illinois_programs.py

# Execute batch updates (each batch updates multiple programs)
python batch1_update.py
python batch2_update.py
python batch3_update.py

# Query programs
python query_example.py

# Convert CSV source to JSONL (if regenerating database)
python convert_to_jsonl_v2.py
```

## Architecture

### Data Flow
```
CACREPUniversityList.csv → convert_to_jsonl_v2.py → cacrep_programs.jsonl → batch*_update.py → enriched JSONL
```

### Key Files
- **cacrep_programs.jsonl** - Working database (974 programs, line-delimited JSON)
- **enrich_illinois_programs.py** - `ProgramEnricher` class with core methods:
  - `load_programs()` / `save_programs()` - JSONL I/O
  - `get_illinois_programs()` - Returns (unenriched, enriched) tuple
  - `update_program(program_id, enrichment_data)` - Adds fields to specific program
  - `get_status_report()` - Returns completion metrics
  - `create_backup()` - Copies JSONL to `.backup` before modifications
- **batch*_update.py** - Batch enrichment scripts that update programs by ID

### Enrichment Pattern
Batch update scripts follow this pattern:
1. Load all programs from JSONL
2. Define enrichment dict keyed by program `id`
3. Merge enrichment data into matching programs
4. Write all programs back to JSONL

Example enrichment fields added per program:
- `tuition_per_credit_hour_in_state`, `tuition_per_credit_hour_out_state`
- `estimated_total_cost`, `credit_hours_required`
- `program_url`, `delivery_format`, `program_length`
- `department_email`, `department_phone`
- `application_fee`, `minimum_gpa`, `application_deadline`
- `clinical_hours`, `licensure_preparation`
- `enrichment_date`, `data_source`, `missing_data_notes`

### Enrichment Status Check
Programs are considered enriched if they have `tuition_per_credit_hour_in_state` field (see `enrich_illinois_programs.py:29`).

## Dependencies

- Python 3
- pandas (for CSV conversion only)
- Standard library: json, datetime, shutil

## Current State

- 974 total programs in database
- 47 Illinois programs total
- **25/47 enriched (53.2% complete)** as of 2025-12-30
- Enrichment progresses via numbered batch scripts

## Enrichment Scope & Filtering

**Focus:** Clinical Mental Health Counseling programs only (M.A. and M.S. degrees)

**Include:**
- M.A. in Clinical Mental Health Counseling
- M.S. in Clinical Mental Health Counseling

**Exclude:**
- Ph.D. and Ed.D. programs (doctoral level)
- M.Ed. and M.S.Ed. programs (education degrees)
- School Counseling (educator licenses, not clinical practice)
- Rehabilitation Counseling (specialized disability services)
- Marriage, Couple and Family Counseling
- College Counseling and Student Affairs
- Counselor Education and Supervision

**Remaining to enrich:** 9 Clinical Mental Health Counseling programs (see ENRICHMENT_FILTER_CRITERIA.md for details)

## Parallel Processing Strategy

### Automated Web Research with Multiple Agents

**Permissions configured:** `.claude/settings.local.json` allows `WebFetch:*` for automated university website research

**Parallel execution approach:**
1. Launch multiple Task agents simultaneously (single message with multiple Task calls)
2. Each agent researches 2-4 programs from assigned universities
3. Agents run independently and return structured enrichment data
4. Compile all results into single batch update script
5. Execute batch update to add all enrichments at once

**Model selection for research agents:**
- **Use Haiku** for parallel research agents (cost-effective, excellent for structured data extraction)
- **Use Sonnet** only if Haiku struggles with specific universities
- **Avoid Opus** (overkill for this straightforward extraction task)

**Reasoning:** Web research is well-defined extraction work with clear examples from batches 1-4. Haiku handles this efficiently at ~75% lower token cost than Sonnet.

**Trial run completed:** 2 agents × 2 universities (4 programs total) validates approach before scaling to full parallel processing

**Time savings:** Sequential processing ~5 min/program × 26 remaining = 130 min. Parallel with 5-6 agents = ~30 min
