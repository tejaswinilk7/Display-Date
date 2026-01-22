
 <html>
<head>
    <title>Display Date</title>

    <script>
        function displayDate() {
            var d = new Date();
            document.getElementById("txtDate").value = d.toLocaleDateString();
            alert("Date is displayed in textbox!");
        }
    </script>
</head>

<body>

    <button onclick="displayDate()">Display Date</button>

    <input type="text" id="txtDate" placeholder="Click button to show date">

</body>
</html>
