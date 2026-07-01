# Phase 4 – SQL Injection

- Configure DVWA Security Level to Low
- Perform Normal Query
- Execute SQL Injection
- Observe Vulnerability

In the User ID box, type: 1 and click Submit. You should see user details displayed.

Now type this into the User ID box and click Submit: 1' OR '1'='1
If this returns all users in the database — congratulations, the SQL injection worked. This is the
attack we will now block.
