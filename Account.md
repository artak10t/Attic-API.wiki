<div class="content-page">
    <div class="content">
            <h1 id="get-started">Activate</h1>
            REQUIRED PRIVILEGE - NONE
            <p>
                Uses <a href="request_activation_token.html">activation_token</a> to activate the associated account.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>token</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Activation token</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "token": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td>-9</td>
                    <td>E_INVALID_TOKEN</td>
                    <td></td>
                    <td>Invalid token</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Change Email</h1>
            REQUIRED PRIVILEGE - NONE/MODERATOR/ADMIN
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>email</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>Size 320, has to have '.' and '@' symbols</td>
                    <td>Account new email</td>
                </tr>
                <tr>
                    <td>token</td>
                    <td>Yes if changing your own email</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td><a href="request_email_token.html">Email token</a></td>
                </tr>
                <tr>
                    <td>session_id</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>MODERATOR/ADMIN</td>
                    <td>Whenever changing foreign account email this field is mandatory</td>
                </tr>
                <tr>
                    <td>account_id</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>MODERATOR/ADMIN</td>
                    <td>Whenever changing foreign account email this field is mandatory. Id of the account whose email will be changed</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "email": "YourCoolNew@email.com",
  "token": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            <h2>RESPONSE</h2>
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td>session_id</td>
                    <td>Session token</td>
                </tr>
                <tr>
                    <td>-1</td>
                    <td>E_NOT_LOGGED_IN</td>
                    <td></td>
                    <td>Invalid session</td>
                </tr>
                <tr>
                    <td>-3</td>
                    <td>E_UNAUTHORIZED</td>
                    <td></td>
                    <td>Account is not a moderator/admin</td>
                </tr>
                <tr>
                    <td>-3</td>
                    <td>E_UNAUTHORIZED</td>
                    <td></td>
                    <td>Foreign account has higher privileges</td>
                </tr>
                <tr>
                    <td>-4</td>
                    <td>E_DISABLED</td>
                    <td></td>
                    <td>Account is disabled</td>
                </tr>
                <tr>
                    <td>-5</td>
                    <td>E_ACTIVATED</td>
                    <td></td>
                    <td>Account is not activated</td>
                </tr>
                <tr>
                    <td>-6</td>
                    <td>E_DOESNT_EXIST</td>
                    <td></td>
                    <td>Foreign account doesn't exist</td>
                </tr>
                <tr>
                    <td>-9</td>
                    <td>E_INVALID_TOKEN</td>
                    <td></td>
                    <td>Invalid token</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                <tr>
                    <td>-52</td>
                    <td>E_FIELD_INVALID</td>
                    <td></td>
                    <td>One of the fiels is not valid</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>


<div class="content-page">
    <div class="content">
            <h1 id="get-started">Change Password</h1>
            REQUIRED PRIVILEGE - NONE/MODERATOR/ADMIN
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>password</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>No space, size 6-32 char, has to have at least one number and capital letter</td>
                    <td>Account new password</td>
                </tr>
                <tr>
                    <td>token</td>
                    <td>Yes if changing your own password</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td><a href="request_password_token.html">Password token</a></td>
                </tr>
                <tr>
                    <td>session_id</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>MODERATOR/ADMIN</td>
                    <td>Whenever changing foreign account password this field is mandatory</td>
                </tr>
                <tr>
                    <td>account_id</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>MODERATOR/ADMIN</td>
                    <td>Whenever changing foreign account password this field is mandatory. Id of the account whose password will be changed</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "password": "YourCoolNewPassword1222",
  "token": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td>session_id</td>
                    <td>Session token</td>
                </tr>
                <tr>
                    <td>-1</td>
                    <td>E_NOT_LOGGED_IN</td>
                    <td></td>
                    <td>Invalid session</td>
                </tr>
                <tr>
                    <td>-3</td>
                    <td>E_UNAUTHORIZED</td>
                    <td></td>
                    <td>Account is not a moderator/admin</td>
                </tr>
                <tr>
                    <td>-3</td>
                    <td>E_UNAUTHORIZED</td>
                    <td></td>
                    <td>Foreign account has higher privileges</td>
                </tr>
                <tr>
                    <td>-4</td>
                    <td>E_DISABLED</td>
                    <td></td>
                    <td>Account is disabled</td>
                </tr>
                <tr>
                    <td>-5</td>
                    <td>E_ACTIVATED</td>
                    <td></td>
                    <td>Account is not activated</td>
                </tr>
                <tr>
                    <td>-6</td>
                    <td>E_DOESNT_EXIST</td>
                    <td></td>
                    <td>Foreign account doesn't exist</td>
                </tr>
                <tr>
                    <td>-9</td>
                    <td>E_INVALID_TOKEN</td>
                    <td></td>
                    <td>Invalid token</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                <tr>
                    <td>-52</td>
                    <td>E_FIELD_INVALID</td>
                    <td></td>
                    <td>One of the fiels is not valid</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Delete</h1>
            REQUIRED PRIVILEGE - USER/ADMIN
            <p>
                Sets account to delete after some time, delete can be canceled by <a href="delete_cancel.html">delete_cancel</a>.
                Time when account will be deleted is defined in the node properties. If also account_id has been passed as a parameter,
                account under that id will be deleted immediately.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>session_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Session id</td>
                </tr>
                <tr>
                    <td>account_id</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>int</td>
                    <td>ADMIN</td>
                    <td>CANNOT BE CANCELED. Immediately deletes foreign account</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td>-1</td>
                    <td>E_NOT_LOGGED_IN</td>
                    <td></td>
                    <td>Invalid session</td>
                </tr>
                <tr>
                    <td>-3</td>
                    <td>E_UNAUTHORIZED</td>
                    <td></td>
                    <td>Account is not an admin</td>
                </tr>
                <tr>
                    <td>-4</td>
                    <td>E_DISABLED</td>
                    <td></td>
                    <td>Account is disabled</td>
                </tr>
                <tr>
                    <td>-5</td>
                    <td>E_NOT_ACTIVATED</td>
                    <td></td>
                    <td>Account is not activated</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Delete Cancel</h1>
            REQUIRED PRIVILEGE - USER
            <p>
                Cancels <a href="delete.html">account delete.</a>
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>session_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Session id</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td>-1</td>
                    <td>E_NOT_LOGGED_IN</td>
                    <td></td>
                    <td>Invalid session</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Get</h1>
            REQUIRED PRIVILEGE - USER/MODERATOR/ADMIN
            <p>
                Get account settings.
            </p>
            Request
            <p>
                <code class="higlighted">'POST/GET' methods are accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>session_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Session id</td>
                </tr>
                <tr>
                    <td>account_id</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>int</td>
                    <td>MODERATOR/ADMIN</td>
                    <td>Returns settings of foreign account</td>
                </tr>
                </tbody>
            </table>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                  <tr>
                      <td>0</td>
                      <td>Success</td>
                      <td></td>
                      <td></td>
                  </tr>
                  <tr>
                      <td>-1</td>
                      <td>E_NOT_LOGGED_IN</td>
                      <td></td>
                      <td>Invalid session</td>
                  </tr>
                  <tr>
                      <td>-3</td>
                      <td>E_UNAUTHORIZED</td>
                      <td></td>
                      <td>Account is not a moderator/admin</td>
                  </tr>
                  <tr>
                      <td>-4</td>
                      <td>E_DISABLED</td>
                      <td></td>
                      <td>Account is disabled</td>
                  </tr>
                  <tr>
                      <td>-5</td>
                      <td>E_NOT_ACTIVATED</td>
                      <td></td>
                      <td>Account is not activated</td>
                  </tr>
                  <tr>
                      <td>-50</td>
                      <td>E_ONLY_POST</td>
                      <td></td>
                      <td>Only POST method allowed</td>
                  </tr>
                  <tr>
                      <td>-51</td>
                      <td>E_FIELD_NOT_SET</td>
                      <td></td>
                      <td>One or more mandatory fields are not set</td>
                  </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {
    "name": "Default Admin",
    "email": "attic1@badikus.com",
    "enabled": 1,
    "activated": 1,
    "access": 0,
    "privileges": 0,
    "max_space": 10737418240,
    "current_space": 0,
    "max_attics_count": 10,
    "current_attics_count": 0,
    "max_folders_count": 1000,
    "current_folders_count": 0,
    "max_files_count": 1000000,
    "current_files_count": 0,
    "created": "2021-09-03 01:18:41",
    "delete_on": null,
    "contact_email": "",
    "contact_phone": "",
    "description": ""
  }
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Register</h1>
            REQUIRED PRIVILEGE - NONE/ADMIN
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>name</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>No space, size 1-64 char</td>
                    <td>Account unique name, will be visible for others and can be changed later</td>
                </tr>
                <tr>
                    <td>email</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>Size 320, has to have '.' and '@' symbols</td>
                    <td>Account email, will be used for login</td>
                </tr>
                <tr>
                    <td>password</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>No space, size 6-32 char, has to have at least one number and capital letter</td>
                    <td>Account password</td>
                </tr>
                <tr>
                    <td>token</td>
                    <td>Yes if registration_mode = 1</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Whenever registration_mode = 1 we are required to provide invitation token</td>
                </tr>
                <tr>
                    <td>session_id</td>
                    <td>Yes if registration_mode = 0</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>ADMIN</td>
                    <td>Whenever registration_mode = 0 or registering foreign account this field is mandatory</td>
                </tr>
                <tr>
                    <td>enabled</td>
                    <td>Yes if session_id is set</td>
                    <td>1</td>
                    <td>int ADMIN</td>
                    <td>1 (true) or 0 (false)</td>
                    <td>Is account enabled</td>
                </tr>
                <tr>
                    <td>privileges</td>
                    <td>Yes if session_id is set</td>
                    <td>2</td>
                    <td>ADMIN, int</td>
                    <td>0 (ADMIN), 1 (MODERATOR), 2 (USER)</td>
                    <td>Account privileges</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "account_name": "boss",
  "email": "guy@attic.com",
  "password": "CoolGuy99"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td>session_id</td>
                    <td>Session token</td>
                </tr>
                <tr>
                    <td>-1</td>
                    <td>E_NOT_LOGGED_IN</td>
                    <td></td>
                    <td>Invalid session</td>
                </tr>
                <tr>
                    <td>-3</td>
                    <td>E_UNAUTHORIZED</td>
                    <td></td>
                    <td>Account is not an admin</td>
                </tr>
                <tr>
                    <td>-4</td>
                    <td>E_DISABLED</td>
                    <td></td>
                    <td>Account is disabled</td>
                </tr>
                <tr>
                    <td>-5</td>
                    <td>E_ACTIVATED</td>
                    <td></td>
                    <td>Account is not activated</td>
                </tr>
                <tr>
                    <td>-9</td>
                    <td>E_INVALID_TOKEN</td>
                    <td></td>
                    <td>Invalid token</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                <tr>
                    <td>-52</td>
                    <td>E_FIELD_INVALID</td>
                    <td></td>
                    <td>One of the fiels is not valid</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {
    "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
  }
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Request Activation Token</h1>
            REQUIRED PRIVILEGE - USER
            <p>
                Sends activation token to <a href="activate.html">activate</a> account.

                If USE_EMAIL_SUBSYSTEM is true in a config.php then uses email associated with session_id to send the activation token,
                otherwise sends activation token directly in data.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>session_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Session id</td>
                </tr>
                <tr>
                    <td>prepend</td>
                    <td>No</td>
                    <td>""</td>
                    <td>string</td>
                    <td></td>
                    <td>Text/Link that will be prepended before the token. Only prepends when USE_EMAIL_SUBSYSTEM is true</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td>session_id</td>
                    <td>Session token</td>
                </tr>
                <tr>
                    <td>-1</td>
                    <td>E_NOT_LOGGED_IN</td>
                    <td></td>
                    <td>Invalid session</td>
                </tr>
                <tr>
                    <td>-4</td>
                    <td>E_DISABLED</td>
                    <td></td>
                    <td>Account is disabled</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                <tr>
                    <td>-52</td>
                    <td>E_FIELD_INVALID</td>
                    <td></td>
                    <td>One of the fiels is not valid</td>
                </tr>
                <tr>
                    <td>-53</td>
                    <td>E_MAIL_FAILED</td>
                    <td></td>
                    <td>Mail sending failed</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {
    "token": "41BE526B1853559BF7AFF953FF035FEB6EBFAFC92668306155D8E16E6581AB4F"
  }
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Request Email Change Token</h1>
            REQUIRED PRIVILEGE - USER
            <p>
                Sends email change token to <a href="change_email.html">change_email.</a>

                USE_EMAIL_SUBSYSTEM in a config.php must be true, otherwise email will not be sent.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>session_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Session id</td>
                </tr>
                <tr>
                    <td>prepend</td>
                    <td>No</td>
                    <td>""</td>
                    <td>string</td>
                    <td></td>
                    <td>Text/Link that will be prepended before the token. Only prepends when USE_EMAIL_SUBSYSTEM is true</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td>session_id</td>
                    <td>Session token</td>
                </tr>
                <tr>
                    <td>-1</td>
                    <td>E_NOT_LOGGED_IN</td>
                    <td></td>
                    <td>Invalid session</td>
                </tr>
                <tr>
                    <td>-4</td>
                    <td>E_DISABLED</td>
                    <td></td>
                    <td>Account is disabled</td>
                </tr>
                <tr>
                    <td>-5</td>
                    <td>E_ACTIVATED</td>
                    <td></td>
                    <td>Account is not activated</td>
                </tr>
                <tr>
                    <td>-10</td>
                    <td>E_USE_EMAIL_SUBSYSTEM</td>
                    <td></td>
                    <td>Requires USE_EMAIL_SUBSYSTEM to be true</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                <tr>
                    <td>-52</td>
                    <td>E_FIELD_INVALID</td>
                    <td></td>
                    <td>One of the fiels is not valid</td>
                </tr>
                <tr>
                    <td>-53</td>
                    <td>E_MAIL_FAILED</td>
                    <td></td>
                    <td>Mail sending failed</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Request Invitation Token</h1>
            REQUIRED PRIVILEGE - USER
            <p>
                Sends invitation token to register new account using <a href="register.html">register.</a>

                If USE_EMAIL_SUBSYSTEM is true in a config.php then uses email associated with session_id to send the invitation token,
                otherwise sends invitation token will not be sent through email.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>session_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Session id</td>
                </tr>
                <tr>
                    <td>email</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>Size 320, has to have '.' and '@' symbols</td>
                    <td>Email where the token will be sent</td>
                </tr>
                <tr>
                    <td>prepend</td>
                    <td>No</td>
                    <td>""</td>
                    <td>string</td>
                    <td></td>
                    <td>Text/Link that will be prepended before the token. Only prepends when USE_EMAIL_SUBSYSTEM is true</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td>session_id</td>
                    <td>Session token</td>
                </tr>
                <tr>
                    <td>-1</td>
                    <td>E_NOT_LOGGED_IN</td>
                    <td></td>
                    <td>Invalid session</td>
                </tr>
                <tr>
                    <td>-4</td>
                    <td>E_DISABLED</td>
                    <td></td>
                    <td>Account is disabled</td>
                </tr>
                <tr>
                    <td>-5</td>
                    <td>E_ACTIVATED</td>
                    <td></td>
                    <td>Account is not activated</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                <tr>
                    <td>-52</td>
                    <td>E_FIELD_INVALID</td>
                    <td></td>
                    <td>One of the fiels is not valid</td>
                </tr>
                <tr>
                    <td>-53</td>
                    <td>E_MAIL_FAILED</td>
                    <td></td>
                    <td>Mail sending failed</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {
    "token": "41BE526B1853559BF7AFF953FF035FEB6EBFAFC92668306155D8E16E6581AB4F"
  }
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Request Password Change Token</h1>
            REQUIRED PRIVILEGE - USER
            <p>
                Sends password change token to <a href="change_password.html">change_password.</a>

                USE_EMAIL_SUBSYSTEM in a config.php must be true, otherwise email will not be sent.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>email</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>Size 320, has to have '.' and '@' symbols</td>
                    <td>Email where the token will be sent</td>
                </tr>
                <tr>
                    <td>prepend</td>
                    <td>No</td>
                    <td>""</td>
                    <td>string</td>
                    <td></td>
                    <td>Text/Link that will be prepended before the token. Only prepends when USE_EMAIL_SUBSYSTEM is true</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td>session_id</td>
                    <td>Session token</td>
                </tr>
                <tr>
                    <td>-10</td>
                    <td>E_USE_EMAIL_SUBSYSTEM</td>
                    <td></td>
                    <td>Requires USE_EMAIL_SUBSYSTEM to be true</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                <tr>
                    <td>-52</td>
                    <td>E_FIELD_INVALID</td>
                    <td></td>
                    <td>One of the fiels is not valid</td>
                </tr>
                <tr>
                    <td>-53</td>
                    <td>E_MAIL_FAILED</td>
                    <td></td>
                    <td>Mail sending failed</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Session End (Logout)</h1>
            REQUIRED PRIVILEGE - USER
            <p>
                Ends session.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>session_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Session id</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Session Start (Login)</h1>
            REQUIRED PRIVILEGE - NONE
            <p>
                Starts new session for the account and returns session_id.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>email</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>Size 320, has to have '.' and '@' symbols</td>
                    <td>Account email, will be used for login</td>
                </tr>
                <tr>
                    <td>password</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>No space, size 6-32 char, has to have at least one number and capital letter</td>
                    <td>Account password</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "email": "guy@attic.com",
  "password": "CoolGuy99"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td>session_id</td>
                    <td>Session token</td>
                </tr>
                <tr>
                    <td>-2</td>
                    <td>E_INVALID_CREDENTIALS</td>
                    <td></td>
                    <td>Invalid credentials</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                <tr>
                    <td>-52</td>
                    <td>E_FIELD_INVALID</td>
                    <td></td>
                    <td>One of the fiels is not valid</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {
    "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
  }
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Session Update</h1>
            REQUIRED PRIVILEGE - USER
            <p>
                Update session time and keep it alive.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>session_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Session id</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Set</h1>
            REQUIRED PRIVILEGE - USER/MODERATOR/ADMIN
            <p>
                Set account settings.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>session_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td>Session id</td>
                </tr>
                <tr>
                    <td>name</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>No space, size 1-64 char</td>
                    <td>Account unique name, will be visible for others and can be changed later</td>
                </tr>
                <tr>
                    <td>access</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>int</td>
                    <td>0 (Private), 1(Authorized), 2(Public)</td>
                    <td>Account access, changing this also changes files access</td>
                </tr>
                <tr>
                    <td>contact_email</td>
                    <td>Yes</td>
                    <td>""</td>
                    <td>String</td>
                    <td>Size 320, has to have '.' and '@' symbols</td>
                    <td>Public email</td>
                </tr>
                <tr>
                    <td>contact_phone</td>
                    <td>Yes</td>
                    <td>""</td>
                    <td>String</td>
                    <td>Size 1-32</td>
                    <td>Public phone</td>
                </tr>
                <tr>
                    <td>description</td>
                    <td>Yes</td>
                    <td>""</td>
                    <td>String</td>
                    <td>Size 1-500</td>
                    <td>Account description</td>
                </tr>
                <tr>
                    <td>account_id</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>MODERATOR/ADMIN</td>
                    <td>Whenever changing foreign account settings this field is mandatory. Id of the account whose settings will be changed</td>
                </tr>
                <tr>
                    <td>enabled</td>
                    <td>Yes if account_id is set</td>
                    <td></td>
                    <td>int</td>
                    <td>1 (true), 0 (false)</td>
                    <td>Is account enabled</td>
                </tr>
                <tr>
                    <td>activated</td>
                    <td>Yes if account_id is set</td>
                    <td></td>
                    <td>int</td>
                    <td>1 (true), 0 (false)</td>
                    <td>Is account activated</td>
                </tr>
                <tr>
                    <td>max_space</td>
                    <td>Yes if account_id is set</td>
                    <td></td>
                    <td>int</td>
                    <td>>= 0</td>
                    <td>Account maximum allowed space in bytes</td>
                </tr>
                <tr>
                    <td>max_attics_count</td>
                    <td>Yes if account_id is set</td>
                    <td></td>
                    <td>int</td>
                    <td>> 0</td>
                    <td>Account maximum allowed attics</td>
                </tr>
                <tr>
                    <td>max_folders_count</td>
                    <td>Yes if account_id is set</td>
                    <td></td>
                    <td>int</td>
                    <td>> 0</td>
                    <td>Account maximum allowed folders</td>
                </tr>
                <tr>
                    <td>max_files_count</td>
                    <td>Yes if account_id is set</td>
                    <td></td>
                    <td>int</td>
                    <td>> 0</td>
                    <td>Account maximum allowed files</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "0849B81E21DB5E52DA9F4EE83053F0C98675F5B9728F698ADECF2635FFB5F307",
  "name": "CoolGuy",
  "access": 2,
  "contact_email": "coolEmail@attic.com"
  "contact_phone": "88814185"
  "description": "Basic account"
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td>-1</td>
                    <td>E_NOT_LOGGED_IN</td>
                    <td></td>
                    <td>Invalid session</td>
                </tr>
                <tr>
                    <td>-3</td>
                    <td>E_UNAUTHORIZED</td>
                    <td></td>
                    <td>Account is not a moderator/admin</td>
                </tr>
                <tr>
                    <td>-3</td>
                    <td>E_UNAUTHORIZED</td>
                    <td></td>
                    <td>Foreign account has higher privileges</td>
                </tr>
                <tr>
                    <td>-4</td>
                    <td>E_DISABLED</td>
                    <td></td>
                    <td>Account is disabled</td>
                </tr>
                <tr>
                    <td>-5</td>
                    <td>E_NOT_ACTIVATED</td>
                    <td></td>
                    <td>Account is not activated</td>
                </tr>
                <tr>
                    <td>-6</td>
                    <td>E_DOESNT_EXIST</td>
                    <td></td>
                    <td>Foreign account doesn't exist</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                <tr>
                    <td>-52</td>
                    <td>E_FIELD_INVALID</td>
                    <td></td>
                    <td>One of the fiels is not valid</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Set Privileges</h1>
            REQUIRED PRIVILEGE - ADMIN
            <p>
                Set account privileges.
            </p>
            Request
            <p>
                <code class="higlighted">Only 'POST' method is accepted</code>
            </p>
            <br>
            TAKES
            <table>
                <thead>
                <tr>
                    <th>Field</th>
                    <th>Mandatory</th>
                    <th>Default</th>
                    <th>Type</th>
                    <th>Constraints</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>session_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>ADMIN</td>
                    <td>Session id</td>
                </tr>
                <tr>
                    <td>account_id</td>
                    <td>YES</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>ADMIN</td>
                    <td>Id of the account whose privileges will be set</td>
                </tr>
                <tr>
                    <td>privileges</td>
                    <td>Yes if session_id is set</td>
                    <td>2</td>
                    <td>ADMIN, int</td>
                    <td>0 (ADMIN), 1 (MODERATOR), 2 (USER)</td>
                    <td>Account privileges</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "0849B81E21DB5E52DA9F4EE83053F0C98675F5B9728F698ADECF2635FFB5F307",
  "account_id": 15,
  "privileges": 1
}
</pre>

            RESPONSE
            <p>
                Returns after request
            </p>
            <table>
                <thead>
                <tr>
                    <th>Error Code</th>
                    <th>Message</th>
                    <th>Data</th>
                    <th>Description</th>
                </tr>
                </thead>
                <tbody>
                <tr>
                    <td>0</td>
                    <td>Success</td>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td>-1</td>
                    <td>E_NOT_LOGGED_IN</td>
                    <td></td>
                    <td>Invalid session</td>
                </tr>
                <tr>
                    <td>-3</td>
                    <td>E_UNAUTHORIZED</td>
                    <td></td>
                    <td>Account is not a admin</td>
                </tr>
                <tr>
                    <td>-4</td>
                    <td>E_DISABLED</td>
                    <td></td>
                    <td>Account is disabled</td>
                </tr>
                <tr>
                    <td>-5</td>
                    <td>E_NOT_ACTIVATED</td>
                    <td></td>
                    <td>Account is not activated</td>
                </tr>
                <tr>
                    <td>-50</td>
                    <td>E_ONLY_POST</td>
                    <td></td>
                    <td>Only POST method allowed</td>
                </tr>
                <tr>
                    <td>-51</td>
                    <td>E_FIELD_NOT_SET</td>
                    <td></td>
                    <td>One or more mandatory fields are not set</td>
                </tr>
                <tr>
                    <td>-52</td>
                    <td>E_FIELD_INVALID</td>
                    <td></td>
                    <td>One of the fiels is not valid</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {}
}
</pre>