# Template engine

The idea behind [a template engine](http://en.wikipedia.org/wiki/Web_template_system) is by combining a **template and core logic** while keeping them **separate** to recive a **complete web page.**

For the purpose of the **single page application**, which this project should be, with using maximum of **jQuery abstraction layer**, a **mini template engine** is built over the top of it.

The mini template engine consists of two parts - **HTML templates and JS logic.**

**HTML** templates are located in **%PROJECT_ROOT%/templates/**, while the **JS files** are located in **%PROJECT_ROOT%/app/client/**

## HTML Template

- Located in **%PROJECT_ROOT%/templates/** folder
- Contains **only the body** of the template (no HTML, HEAD, BODY tags)
- Contains a container for the N-length renderable parts (e.g. 0 to N answers per question)
- Does not contain any script tags

## Javascript module

- Located in **%PROJECT_ROOT%/app/client/** folder
- Has to be added in **__clientModules** array in **%PROJECT_ROOT%/app/core/App.js**
- Most probably has to contact the **service** or somehow recieve the data structure
- Has to load the relevant template(s) upon certain actions. **The less templates is loading, the better.**

## Tutorial

- Go to project root, open index.html and create an anchor with some text and with **id** "**renderAnswers**"
- Go to templates folder and create template named "**answers.html**"
- Because we need to render the answer body (we are not aware how many answers we will render), we will create a container div with **ID** "**answer**" and a N-length clonable div with **class** "**answers**". The HTML should look like this:
``` haxe
<div id="answers">
    <div class="answer">
    </div>
</div>
```

- For each answer we will clone the answers div and inject information there.
- Go to client scripts folder and create a js module named "**Answers.js**"
- Go to core scripts folder, open **App.js** and add '**Answers**' in **__clientModules** array
- Go **back** to **Answers.js** and upon click on **id=renderAnswers **contact the Parse API Answers resource ( https://api.parse.com/1/classes/Answers ) with GET request via **Ajax.call()**. On success load the "**answers**" template via **Template.load()**. On success take the response from the API, iterate over it, create as much div's are needed and append the "**answerText**" value for each iteration to the div with class "**answer**". The code might look like:
- Object or JSON string as parameters to be sent through the request should be passed before the callback. In our example we don't need any, so we send an empty object.

``` haxe
$(document).ready(function() {
    $("#renderAnswers").click(function() {
        Ajax.call("https://api.parse.com/1/classes/Answers", "GET", {}, function(data) {
            Template.load("question", function() {
                for (var i = 0; i < data.results.length; i++) {
                    var el = $(".answer").last();
                    $(el).parent().append($(el).clone());
                    $(el).append(data.results[i].answerText);
                }
            })
        })
    })
});
```

- Now go to your index page and click the link with the "**renderAnswers**" id.
