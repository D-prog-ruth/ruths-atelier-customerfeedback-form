<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Ruths Atelier Form</title>
</head>

<body style="font-family: Arial; max-width: 500px; margin: auto;">

<h2>Customer Feedback Form</h2>

<form id="form">

  <input id="name" placeholder="Name" required><br><br>

  <input id="phone" placeholder="Phone" required><br><br>

  <input id="location" placeholder="Location" required><br><br>

  <input id="age" type="number" placeholder="Age" required><br><br>

  <textarea id="comments" placeholder="Comments"></textarea><br><br>

  <button type="submit">Submit</button>

</form>

<p id="msg"></p>

<script>
document.getElementById("form").addEventListener("submit", async function(e) {
    e.preventDefault();

    const data = {
        fields: {
            Name: document.getElementById("name").value,
            Phone: document.getElementById("phone").value,
            Location: document.getElementById("location").value,
            Age: Number(document.getElementById("age").value),
            Comments: document.getElementById("comments").value
        }
    };

    const response = await fetch("https://api.airtable.com/v0/YOUR_BASE_ID/YOUR_TABLE_NAME", {
        method: "POST",
        headers: {
            "Authorization": "Bearer YOUR_AIRTABLE_TOKEN",
            "Content-Type": "application/json"
        },
        body: JSON.stringify(data)
    });

    if (response.ok) {
        document.getElementById("msg").innerText = "Submitted successfully!";
        document.getElementById("form").reset();
    } else {
        document.getElementById("msg").innerText = "Submission failed.";
    }
});
</script>

</body>
</html>
