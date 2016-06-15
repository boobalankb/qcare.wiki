# QCare API Endpoints

These are the API endpoints at present for QCare. This page will be updated once new endpoints have been added.

### Registration
<table>
    <tr>
        <td>Endpoint</td>
        <td> <code>POST</code> http://local.qcare.com/api/v1/register</td>
    </tr>
    <tr>
        <td>Fields</td>
        <td>name, email, password</td>
    </tr>
</table>

### Login
<table>
    <tr>
        <td>Endpoint</td>
        <td> <code>POST</code> http://local.qcare.com/api/v1/login</td>
    </tr>
    <tr>
        <td>Fields</td>
        <td>email, password</td>
    </tr>
</table>

### Password Reset
<table>
    <tr>
        <td>Endpoint</td>
        <td> <code>POST</code> http://local.qcare.com/api/v1/password/email</td>
    </tr>
    <tr>
        <td>Fields</td>
        <td>email</td>
    </tr>
    <tr>
        <td></td>
        <td>Checks whether the passed email is registered</td>
    </tr>
</table>

<table>
    <tr>
        <td>Endpoint</td>
        <td> <code>GET</code> http://local.qcare.com/api/v1/password/reset/{token}</td>
    </tr>
    <tr>
        <td>Fields</td>
        <td>{token} - valid token replaced</td>
    </tr>
    <tr>
        <td></td>
        <td>Returns back the password reset token and email to be used for resetting password (see next endpoint)</td>
    </tr>
</table>

<table>
    <tr>
        <td>Endpoint</td>
        <td> <code>POST</code> http://local.qcare.com/api/v1/password/reset </td>
    </tr>
    <tr>
        <td>Fields</td>
        <td> email, token, password, password_confirmation </td>
    </tr>
    <tr>
        <td></td>
        <td>Resets user password</td>
    </tr>
</table>