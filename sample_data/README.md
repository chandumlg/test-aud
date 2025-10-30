# Sample Data for PEX Profiles Project

## Overview

This directory contains sample CSV data for the PEX user profiles project. The data has been generated following the systematic process outlined in `memory-bank/sample_data_generation.md`.

**Dataset Size**: ~5 rows per table
**Date Range**: 2025-06-15 to 2025-06-19 (5 days)
**Purpose**: Testing and development of the profiles project

## Generated Files

### PEX Platform Tables (8 files)
1. **PEX_OLAP.SECURITY.IDENTITY.csv** - User identity information (5 rows)
2. **PEX_OLAP.SECURITY.IDENTITYCONTACT.csv** - Email contact information (5 rows)
3. **PEX_OLTP.BUSINESS.CUSTOMER.csv** - Customer dimension (5 rows)
4. **PEX_OLTP.BUSINESS.ACCOUNT.csv** - Business account dimension (5 rows)
5. **PEX_OLAP.SECURITY.GROUP.csv** - Security groups (5 rows)
6. **PEX_OLAP.SECURITY.USER.csv** - Dashboard users (5 rows)
7. **PEX_OLAP.SECURITY.GROUPXUSER.csv** - User-Group junction (5 rows)
8. **PEX_OLTP.SECURITY.APPLICANTINVITE.csv** - Applicant invitations (5 rows)

### Salesforce Tables (3 files)
9. **CRMDATA_SFDC.RAW.ACCOUNT.csv** - Salesforce accounts (5 rows)
10. **CRMDATA_SFDC.RAW.CONTACT.csv** - Salesforce contacts (5 rows)
11. **CRMDATA_SFDC.RAW.LEAD.csv** - Salesforce leads (5 rows)

### RudderStack Event Tables (5 files)
12. **RUDDERSTACK_PROD.WWW_SITE.IDENTIFIES.csv** - WWW site identify events (5 rows)
13. **RUDDERSTACK_PROD.WWW_SITE.TRACKS.csv** - WWW site track events (5 rows)
14. **RUDDERSTACK_PROD.START_SITE.IDENTIFIES.csv** - Start site identify events (5 rows)
15. **RUDDERSTACK_PROD.DASHBOARD.TRACKS.csv** - Dashboard track events (7 rows)
16. **RUDDERSTACK_PROD.DASHBOARD.IDENTIFIES.csv** - Dashboard identify events (5 rows)

## Data Characteristics

### Referential Integrity
The data maintains proper referential integrity across tables:
- Users (10001-10005) are linked to Identities (30001-30005)
- Identities are linked to Email Contacts (70001-70005)
- Users are linked to Groups (40001-40005) via GROUPXUSER junction
- Groups are linked to Business Accounts (50001-50005)
- Business Accounts are linked to Customers (20001-20005)
- Applicants (100001-100005) have corresponding email addresses

### ID Relationships
Each user has consistent IDs across different systems:
- **User 1**: dashboard_user_id=10001, email=john.doe@acmecorp.com, sfdc_contact_id=0031234567890ABC01, platform_applicant_id=100001
- **User 2**: dashboard_user_id=10002, email=jane.smith@techstart.com, sfdc_contact_id=0031234567890ABC02, platform_applicant_id=100002
- **User 3**: dashboard_user_id=10003, email=bob.johnson@businessinc.com, sfdc_contact_id=0031234567890ABC03, platform_applicant_id=100003
- **User 4**: dashboard_user_id=10004, email=alice.williams@enterprise.com, sfdc_contact_id=0031234567890ABC04, platform_applicant_id=100004
- **User 5**: dashboard_user_id=10005, email=charlie.brown@startup.net, sfdc_contact_id=0031234567890ABC05, platform_applicant_id=100005

### CSV Formatting
All CSVs follow the proper quoting convention:
- ✅ **String values**: Quoted with single quotes (`'value'`)
- ✅ **Numeric values**: Unquoted (`12345`, `true`, `false`)
- ✅ **Timestamp values**: Quoted (`'2025-06-15 10:00:00'`)
- ✅ **NULL values**: Empty (no quotes)

## Documentation Files

In the parent directory (`/Users/sp/rudderstack/codes/wht/samples/pex/packages/foundation/`):

1. **data_overview_helper.txt** - Detailed analysis documentation including:
   - Entity and ID type definitions
   - Input model to table mappings
   - SQL template model documentation
   - Entity var definitions
   - Column discovery sources
   - Analysis notes and patterns

2. **data_overview.csv** - Comprehensive column documentation with:
   - Fully qualified table names
   - Column names and data types
   - Example values
   - Business metadata and usage notes

## Using This Data

### Loading Data
You can load this data into your test warehouse using standard CSV import methods for your specific warehouse type (Snowflake, BigQuery, Postgres, etc.).

### Testing the Project
Once loaded, you can test the profiles project:
```bash
# Compile the project
pb compile -p /Users/sp/rudderstack/codes/wht/samples/pex/packages/foundation

# Run the project
pb run -p /Users/sp/rudderstack/codes/wht/samples/pex/packages/foundation
```

### Expected Behavior
With this sample data:
- **ID Stitcher** should create 5 distinct user profiles (one per user)
- **Entity Vars** should calculate:
  - `platform_customer_id`: Earliest associated customer ID per user
  - `platform_customer_name`: Customer name per user
  - `first_dashboard_login`: First login date per user (2025-06-15 to 2025-06-19)
  - `last_dashboard_login`: Last login date per user
  - `has_dashboard_login`: Should be 1 for users 1-5 (all have login_success events)
- **Feature Views** should be generated with appropriate ID types

## ⚠️ Manual ID Edge Creation (DEVELOPER TASK)

As outlined in the data generation guide, **creating overlapping IDs for testing ID stitcher edge cases is a MANUAL task** that should be performed by a human developer.

### Why Manual?
- Requires understanding of business logic and stitching requirements
- Needs careful consideration of which edges to create
- Involves intentionally creating data overlaps

### How to Create ID Edges

If you want to test ID stitching with overlapping identities, you can manually edit the CSV files to create ID overlaps. For example:

#### Example 1: Merge User 1 and User 2 via Email
Edit `PEX_OLAP.SECURITY.IDENTITYCONTACT.csv`:
```csv
# Before:
70001,30001,'john.doe@acmecorp.com',5
70002,30002,'jane.smith@techstart.com',5

# After (User 1 and User 2 now share the same email):
70001,30001,'shared@example.com',5
70002,30002,'shared@example.com',5
```

#### Example 2: Merge User 3 and User 4 via Platform Applicant ID
Edit `PEX_OLTP.SECURITY.APPLICANTINVITE.csv` and `RUDDERSTACK_PROD.START_SITE.IDENTIFIES.csv`:
```csv
# Make User 3 and User 4 share the same applicant ID (100003)
```

### Testing ID Stitcher
After creating manual edges:
1. Reload the modified CSV data
2. Run the profiles project
3. Check the ID stitcher output tables to verify edges were created
4. Validate that the expected users were merged into the same entity

## Data Quality Validation

### Checklist
- ✅ All 16 input tables have CSV files
- ✅ Referential integrity maintained across tables
- ✅ Proper CSV quoting (strings quoted, numbers unquoted)
- ✅ Valid date/timestamp formats
- ✅ No trailing whitespace
- ✅ Consistent ID patterns
- ✅ Business logic preserved (SCD Type 2 for ACCOUNT/CUSTOMER tables)

### Known Patterns
- **SCD Type 2**: ACCOUNT and CUSTOMER tables use `RowEndTimestamp` = `'9999-12-31 23:59:59.999'` for current records
- **Email Filtering**: All user emails use valid business domains (no @pexcard.com or @softjourn.com to avoid filters)
- **Dashboard Login Events**: All users have at least one `login_success` event for entity var calculation

## Troubleshooting

### If profiles project fails to compile/run:
1. **Check table names**: Ensure warehouse tables match the fully qualified names in `inputs.yaml`
2. **Verify column casing**: Some warehouses are case-sensitive; check quoted column names
3. **Review filters**: The project has extensive email and ID filtering; ensure test data doesn't match exclusion patterns
4. **Check timestamps**: Ensure timestamp formats match your warehouse requirements

### If ID stitcher produces unexpected results:
1. **Review ID types**: Check `pb_project.yaml` for ID type filters
2. **Check exclusion models**: Models like `pexSecurityUsersSummarizedExcluded` filter out certain users
3. **Verify edge sources**: ID stitcher uses specific inputs defined in `sql_models.yaml`

## Next Steps

1. ✅ Load CSV data into test warehouse
2. ✅ Verify table structures match input definitions
3. ⚠️ **[MANUAL]** Optionally create ID edges for stitching tests
4. ✅ Compile the profiles project
5. ✅ Run the profiles project
6. ✅ Validate output feature views and ID stitcher results

## Contact

For questions about this sample data or the data generation process, refer to:
- `memory-bank/sample_data_generation.md` - Comprehensive data generation guide
- `data_overview_helper.txt` - Detailed project analysis
- `data_overview.csv` - Column-level documentation

