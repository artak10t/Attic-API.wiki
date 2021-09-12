<div class="content-page">
    <div class="content">
            <h1 id="get-started">Upload</h1>
            REQUIRED PRIVILEGE - USER
            <p>
                Upload new file.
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
                    <td>No space, size 1-255 char</td>
                    <td>File name</td>
                </tr>
                <tr>
                    <td>attic_id</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td>folder_id</td>
                    <td>No</td>
                    <td>No Default</td>
                    <td>string</td>
                    <td>null (If root)</td>
                    <td>Where the file will be uploaded</td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4",
  "name": "fileCool"
  "attic_id": 2,
  "folder_id": 13,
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
                    <td>-6</td>
                    <td>E_DOESNT_EXIST</td>
                    <td></td>
                    <td>Attic doesn't exist</td>
                </tr>
                <tr>
                    <td>-6</td>
                    <td>E_DOESNT_EXIST</td>
                    <td></td>
                    <td>Attic doesn't belong to given account</td>
                </tr>
                <tr>
                    <td>-6</td>
                    <td>E_DOESNT_EXIST</td>
                    <td></td>
                    <td>Folder doesn't exist</td>
                </tr>
                <tr>
                    <td>-6</td>
                    <td>E_DOESNT_EXIST</td>
                    <td></td>
                    <td>Folder doesn't belong to given account</td>
                </tr>
                <tr>
                    <td>-11</td>
                    <td>E_MAX_COUNT</td>
                    <td></td>
                    <td>Max folder depth reached</td>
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
                Immediately deletes file.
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
                    <td>file_id</td>
                    <td>Yes</td>
                    <td>No Default</td>
                    <td>int</td>
                    <td></td>
                    <td></td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "session_id": "942A5659AD83851E54BC8D818764BE9D126F25E510EC9C233AE57F25D757BBD4",
  "file_id": 3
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