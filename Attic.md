<div class="content-page">
    <div class="content">
            <h1 id="get-started">Create</h1>
            REQUIRED PRIVILEGE - USER/ADMIN
            <p>
                Create new attic.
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
                    <td>Attic unique name within account</td>
                </tr>
                <tr>
                    <td>account_id</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>ADMIN</td>
                    <td>Whenever creating foreign attic this field is mandatory. Id of the account where new attic will be created</td>
                </tr>
                <tr>
                    <td>enabled</td>
                    <td>Yes if account_id is set</td>
                    <td></td>
                    <td>ADMIN, int</td>
                    <td>1 (true), 0 (false)</td>
                    <td>Is attic enabled</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4",
  "name": "Attic1"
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
                    <td>Account is not a admin</td>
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
                Immediately deletes attic. Won't delete if inside files exist.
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
                    <td>attic_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>int</td>
                    <td></td>
                    <td>Attic id</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4",
  "attic_id": 16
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
                    <td>-6</td>
                    <td>E_DOESNT_EXIST</td>
                    <td></td>
                    <td>Attic doesn't exist</td>
                </tr>
                <tr>
                    <td>-12</td>
                    <td>E_CANT_DELETE</td>
                    <td></td>
                    <td>Attic is not empty</td>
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
  "data": { }
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Get</h1>
            REQUIRED PRIVILEGE - USER/MODERATOR/ADMIN
            <p>
                Get attic settings.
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
                    <td>attic_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>int</td>
                    <td></td>
                    <td>Attic id</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4",
  "attic_id": 16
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
                    <td>Attic doesn't exist</td>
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
    "account_id": 1,
    "name": "Attic1",
    "enabled": 1,
    "access": 0,
    "description": "aaa"
  }
}
</pre>

<div class="content-page">
    <div class="content">
            <h1 id="get-started">Set</h1>
            REQUIRED PRIVILEGE - USER/ADMIN
            <p>
                Set attic settings.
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
                    <td>attic_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>int</td>
                    <td></td>
                    <td>Attic id</td>
                </tr>
                <tr>
                    <td>name</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>No space, size 1-64 char</td>
                    <td>Attic unique name within account</td>
                </tr>
                <tr>
                    <td>access</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>int</td>
                    <td>0 (Private), 1(Authorized), 2(Public)</td>
                    <td>Attic access, changing this also changes files access</td>
                </tr>
                <tr>
                    <td>description</td>
                    <td>Yes</td>
                    <td>""</td>
                    <td>String</td>
                    <td>Size 1-500</td>
                    <td>Attic description</td>
                </tr>
                <tr>
                    <td>enabled</td>
                    <td>Yes if attic_id is from foreign account</td>
                    <td></td>
                    <td>ADMIN, int</td>
                    <td>1 (true), 0 (false)</td>
                    <td>Is attic enabled</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4",
  "attic_id": 16,
  "name": "Attic1",
  "access": 2,
  "name": "Sample attic"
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
                    <td>Attic doesn't exist</td>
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