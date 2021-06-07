# A9 Using Components with Known Vulnerabilities

Use may be made of components where the versions they use are not known. These components may have a known vulnerability that has been reported and possibly fixed in later versions. 

## Axios 0.20.0

This is the case of the version of axios, the HTTP client used in the application. This, in its version 0.19.0, has an associated SSRF (Server-Side Request Forery) vulnerability in which an attacker could bypass a proxy by providing a URL that responds with a redirect to a restricted host or IP address. Version 0.20.0 is used in the application, but this bug has not been fixed until version 0.21.1.

Taking all this into account, it can be concluded that you should always use official and up-to-date components. If possible, monitor the components for reported vulnerabilities and remove unused and unnecessary components.
***

## V-html

The VueJS directive called "v-html" provides the functionality to generate real HTML. Even in the definition within VueJS, you can see that it warns that it can lead to an XSS vulnerability, as we have seen above in the XSS section. In this app, you can see that we let the user generate HTML when the user post their publications, and this funcionality comes over using v-html. This is used in the search filters too, as it happens in the main screen:

```Javascript
<div class="ml-5 col-xs-3">
    <input class="form-control" v-model="attack"/>
</div>
<div class="ml-5 col-xs-8">
    <h4><span class="badge badge-green">Showing results that match the title with: </span> <span class="badge badge-info" v-html="attack"></span></h4>
</div>
```

Even if you try to avoid v-html, VueJS has several libraries in which v-html is used, for example in the Vuxcite library. This would cause an indirect use of this directive and could lead to an XSS attack.

Therefore, we must always keep in mind that we must sanitise all user input and even more so when we have this type of HTML generation functionality. And, in the case of using external libraries, check that they are not using directives such as v-html.