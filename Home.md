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

**Simple Password Reset**
<table>
    <tr>
        <td>Endpoint</td>
        <td> <code>POST</code> http://local.qcare.com/api/v1/password/reset </td>
    </tr>
    <tr>
        <td>Fields</td>
        <td> email </td>
    </tr>
    <tr>
        <td></td>
        <td> Retrieves user password and emails it to his/her email ID </td>
    </tr>
</table>

### NOTE:
All protected api requests beyond login should send an HTTP Authorization header with the bearer token.
{token} should be replaced with actual auth token returned by login response
<table>
    <tr>
        <td>HTTP Header Key</td>
        <td>Value</td>
    </tr>
    <tr>
        <td> Authorization </td>
        <td> Bearer {token} </td>
    </tr>
</table>


### Category List
<table>
    <tr>
        <td>Endpoint</td>
        <td> <code>GET</code> http://local.qcare.com/api/v1/category</td>
    </tr>
    <tr>
        <td>Fields</td>
        <td>per_page (optional) - Number of items per page</td>
    </tr>
</table>

### Charities List
<table>
    <tr>
        <td> Endpoint</td>
        <td> <code>GET</code> http://local.qcare.com/api/v1/charities</td>
    </tr>
    <tr>
        <td>Fields</td>
        <td>
        	q (string) - Search by charity name <hr />
        	category (id) - filters charities by this category <hr />
        	cause (string) - filters charities that are tagged with this cause <hr />

        	NOTE: All these three params should be passed for geo based search, failing will bypass geo search and return results for any other filter applied<br />

        	lat (string) - Geo Representational latitude co-ordinate <hr />
        	lng (string) - Geo Representational longitude co-ordinate <hr />
        	distance (int) - Radius from lat, lng to be searched <hr />

        	page (int) - page number <br />
        	per_page (int) - number of items per page
        </td>
    </tr>
</table>

### Charity Detail
<table>
    <tr>
        <td> Endpoint</td>
        <td> <code>GET</code> http://local.qcare.com/api/v1/charities/{id}</td>
    </tr>
    <tr>
        <td>Fields</td>
        <td>
        	{id} (required) - Replace with actual charity ID
        </td>
    </tr>
</table>