# Generic server

Generic logging server required variables.

### PORT
Port where the server should run.

### DB_MODULE
Name of the .js file in the modules directory that should be used as implementation for the endpoints functions. This variable can be useful to control the DB used to store the logs.

### TOKEN_SECRET
The token secret used by [JWT](https://jwt.io/) for authentication with the server.

# MongoDB implementation

[MongoDB](https://www.mongodb.com/cloud/atlas/lp/try4?utm_content=controlhterms&utm_source=google&utm_campaign=search_gs_pl_evergreen_atlas_core_prosp-brand_gic-null_emea-pt_ps-all_desktop_eng_lead&utm_term=mongodb&utm_medium=cpc_paid_search&utm_ad=e&utm_ad_campaign_id=12212624551&adgroup=115749716383&cq_cmp=12212624551&gad_source=1&gclid=CjwKCAiAmsurBhBvEiwA6e-WPOjfjClxQNUbHPQKGJW_OzdKVMAlXPCQj793c-yMRRNqjFq8MeXDcxoCwFAQAvD_BwE) specific implementation variables.

### DB_URL
Database URL.

### DB_NAME
Database name.

### DEFAULT_LOGS_PER_PAGE
Use in pagination to determine how many logs are displayed per page in case the value is not provided in the request.

### JWT_EXPIRATION
Lifetime of the [JWT](https://github.com/auth0/node-jsonwebtoken) token, defaults to 30min. Uses [vercel/ms](https://github.com/vercel/ms).