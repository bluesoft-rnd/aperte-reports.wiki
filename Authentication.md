**Aperte-Reports takes advantage of the fact that Liferay Portal already has an LDAP integration module. This is very handy. We can use all the information that Liferay stores about users to maintain our reporting cases.**

## Configuring the authentication ##
A really good tutorial on configuring Liferay's authentication can be found [here](http://www.liferay.com/community/wiki/-/wiki/Main/LDAP+with+AD+in+Liferay+6.0.5).

Most important here is, that once we log in to Liferay, we can configure our portlets according to our needs, change the permissions, manage portal's layout etc. The email addresses, logins and other information about application users that Aperte-Reports uses come from the Liferay's authentication module.

## Accessing Liferay user roles in Vaadin ##
Accessing user roles in Liferay/Vaadin nvironment is quite simple once your main application class implements **`PortletApplicationContext2.PortletListener`** interface. This interface lets you listen to incoming portlet render, action, resource and event requests.
To register the listener within the context one can do this (considering the `Application` class also implements `PortletListener` interface):
```
ApplicationContext applicationContext = getContext();
if (applicationContext instanceof PortletApplicationContext2) {
   PortletApplicationContext2 portletCtx = (PortletApplicationContext2) applicationContext;
   portletCtx.addPortletListener(this, this);
}
```

Now we are ready to handle render requests which contain the information about the user. Below is an exceprt of code that strips the request of various information:
```
public void handleRenderRequest(RenderRequest request, RenderResponse response, Window window) {
  // current portal locale
  Locale currentLocale = request.getLocale();
  User currentUser = null;
  try {
    User currentUser = PortalUtil.getUser(request);
  } catch (PortalException e) {
    // something went wrong, we should handle it
  } catch (SystemException e) {
    // something went terribly wrong, we should handle it
  }
  // the roles
  List<Role> roles = currentUser.getRoles();
  // other users
  List<User> liferayUsers = UserLocalServiceUtil.getCompanyUsers(currentUser.getCompanyId(), 0, Integer.MAX_VALUE);
  // ... rest of the code
}
```