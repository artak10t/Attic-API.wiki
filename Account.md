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