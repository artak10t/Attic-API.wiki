<div class="content-page">
    <div class="content">
            <h1 id="get-started">Get</h1>
            REQUIRED PRIVILEGE - NONE
            <p>
                Get node settings.
            </p>
            Request
            <p>
                <code class="higlighted">'POST/GET' methods are accepted</code>
            </p>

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
                    <td>All node information</td>
                    <td></td>
                </tr>
                </tbody>
            </table>
        EXAMPLE

<pre>
{
  "code": 0,
  "msg": "",
  "data": {
    "fqdn": "attic.com",
    "registration_mode": 0,
    "session_timeout": 1440,
    "activation_invitation_tokens_timeout": 4320,
    "password_email_tokens_timeout": 60,
    "account_expire_delete_timeout": 14400,
    "max_space": 10737418240,
    "max_attics_count": 10,
    "max_folders_count": 10000,
    "max_files_count": 100000000,
    "max_depth": 100
  }
}
</pre>