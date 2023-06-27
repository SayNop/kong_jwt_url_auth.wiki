# Welcome to the Kong_Jwt_Url_Auth wiki!

## Plugin Env
- Kong Version: 1.1.3
- Postgresql Version: 9.6.24
- Redis Version: 5.0.4

## Install Plugins
- Step 0: Make sure all dependencies are installed. (Kong, Postgresql, Redis)

- Step 1: Download the zip and unzip to get plugin folder.

- Step 2: Edit your configurations in schema.lua, such as "jwt secret key", "redisHost", etc. 

- Step 3: Move plugin folder into /usr/local/share/lua/5.1/kong/plugins.

- Step 4: Create tables in Postgresql.
```sql
CREATE TABLE login_user(
phone CHAR(11) PRIMARY KEY NOT NULL,
username VARCHAR(15) NOT NULL,
password VARCHAR(15) NOT NULL,
level smallint DEFAULT 0);

# insert user information, such as
# insert into login_user (phone, username, password, level) values ('13011111111', 'alice', '88888888', 1);


CREATE TABLE api_mgr(
sign VARCHAR(51) PRIMARY KEY,
path VARCHAR(50) NOT NULL,
service smallint NOT NULL,
auth_level smallint DEFAULT 0);

# insert all api information. Field "sign" = "service" concat "path" .
```

- Step 5: Insert "kong_jwt_url_auth" into /usr/local/share/lua/5.1/kong/constants.lua.

- Step 6: Restart Kong.

<br>
More information on ["README file"]("https://github.com/SayNop/kong_jwt_url_auth/blob/main/README.md")