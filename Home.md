# Welcome
Welcome to the irsfa wiki!

This is a Laravel library for IRSFA Api. Check out the documentation [here](https://developer.irsfa.id/documentation/?php#introductions)

For how to use this library, see documentation below:

## Authentication
Irsfa APIs is using OAuth 2.0 as the authorization framework. This library should handle this for you.

Set the client_id, client_secret and base_url at `config/irsfa.php`, or you can add more line in the `.env` file like this:
```env
IRSFA_CLIENT_ID=your_client_id
IRSFA_CLIENT_SECRET=your_client_secret
IRSFA_BASE_URL=https://sandbox.irsfa.id/backend
```

If the authorization failed, will throw an Exception `Cdvedia\Irsfa\Exceptions\AuthenticationFailed` in every request you've made,
you should handle this exception by your own way.

## Contact
### Create Registrant / Create Contact
Usage example:
```php
class HomeController extends Controller
{
    public function index()
    {
        # look at the Request section in documentation for the rest of params
        $params = [...];
        $result = \Irsfa\Contact::create($params);
        dd($result);
    }
}
```
For more information see the [documentation](https://developer.irsfa.id/documentation/?php#create-registrant--create-contact)
### Update Registrant / Update Contact
Usage example:
```php
class HomeController extends Controller
{
    public function index()
    {
        # look at the Request section in documentation for the rest of params
        $params = [...];
        $result = \Irsfa\Contact::update($params);
        dd($result);
    }
}
```
For more information see the [documentation](https://developer.irsfa.id/documentation/?php#update-registrant--update-contact)
### Get Contact/Registrant List
Usage example:
```php
class HomeController extends Controller
{
    public function index()
    {
        # look at the Request section in documentation for the rest of params
        $params = [...];
        $result = \Irsfa\Contact::getContact($params);
        dd($result);
    }
}
```
For more information see the [documentation](https://developer.irsfa.id/documentation/?php#get-contactregistrant-list)