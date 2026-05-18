# hw35
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript Object Properties Assignment</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
            background-color: #f4f7f6;
            color: #333;
        }
        .container {
            background-color: #fff;
            padding: 20px 40px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.05);
            max-width: 600px;
            margin: 0 auto;
        }
        h2 {
            color: #2c3e50;
            border-bottom: 2px solid #ecf0f1;
            padding-bottom: 10px;
        }
        pre {
            background-color: #272822;
            color: #f8f8f2;
            padding: 15px;
            border-radius: 5px;
            font-family: 'Courier New', Courier, monospace;
            overflow-x: auto;
        }
        .highlight {
            font-weight: bold;
            color: #e74c3c;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Object Manipulation Results</h1>
    
    <h2>1. Original Properties Listed</h2>
    <p id="properties-list"></p>
    
    <h2>2. Remaining Object Properties (After deleting <span class="highlight">age</span>)</h2>
    <pre id="object-output"></pre>
</div>

<script>
    // 1. Define the sample object
    var Person = {
        firstName : "Tony",
        lastName : "Lee",
        age : 50,
        eyeColor : "Blue"
    };

    // 2. List all properties of the object
    // Object.keys() returns an array of a given object's own enumerable property names
    var allProperties = Object.keys(Person);
    
    // Display the properties on the web page
    document.getElementById("properties-list").innerHTML = 
        "<strong>Properties found:</strong> " + allProperties.join(", ");

    // 3. Delete the 'age' property from the object
    delete Person.age;

    // 4. Print the object after deleting the property
    // JSON.stringify converts the object to a string format so it displays cleanly in HTML
    document.getElementById("object-output").textContent = JSON.stringify(Person, null, 4);
</script>

</body>
</html>
