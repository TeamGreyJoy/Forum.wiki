To log in Parse.com DB you have to send a GET request to the /1/login endpoint with username and password as URL-encoded parameters:
``` haxe
curl -X GET \
  -H "X-Parse-Application-Id: UYWVoDe8RusQmxyZ4HZhkLxYC0sVR0lV6pM8RECE" \
  -H "X-Parse-REST-API-Key: YbUmvG1QEasOSFwt6rvJ8CYEY9T5bESlwxMSWzbY" \
  -G \
  --data-urlencode 'username=cooldude6' \
  --data-urlencode 'password=p_n7!-e8' \
  https://api.parse.com/1/login
```

The response body is a JSON object containing all the user-provided fields except password. It also contains the createdAt, updatedAt, objectId, and **sessionToken** fields:
``` haxe
{
  "username": "cooldude6",
  "phone": "415-392-0202",
  "createdAt": "2011-11-07T20:58:34.448Z",
  "updatedAt": "2011-11-07T20:58:34.448Z",
  "objectId": "g7y9tkhB7O",
  "sessionToken": "pnktnjyb996sj4p156gjtp4im"
}
```

I used the sessionToken to check if an user is already logged with the help of the function **checkLoggedIn()**:
``` haxe
function checkLoggedIn() {
    var url = "https://api.parse.com/1/users/me";
    var method = "GET";
    var PARSE_APP_ID = "QFDHAYIxgeNrofyDI6kABUANT5QLOU0czweGbM0E";
    var PARSE_REST_KEY = "yZ9U8A0vlHViGVwmlL85cPrADPtBy3DTnuYj2VfP";
    var token = cookie.get("sessionToken");
    if(token) {
        token = token.split(/=(\w+)/)[1];
    } else{
        token = undefined;
    }

    return $.ajax({
        method: method,
        headers: {
            "X-Parse-Application-Id": PARSE_APP_ID,
            "X-Parse-REST-API-Key": PARSE_REST_KEY,
            "X-Parse-Session-Token": token
        },
        url: url
    });
}
```
Here is the main logic of the implementation:
<ol>
  <li>When you log in the sessionToken is saved to a cookie.</li>
  <li>The function **checkLoggedIn()** checks if the saved sessionToken is a valid user in the DB.</li>
  <li>The function have to be called before every **ajax** call to authenticate that the user have permissions to do that call.</li>
  <li>When you log out, the value "sessionToken" from the created cookie is deleted.</li>
</ol>