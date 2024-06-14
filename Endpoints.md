This section should detail all available endpoints, their methods, parameters, and examples.


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>API Endpoints</title>
</head>
<body>
    <h1>API Endpoints</h1>

    <h2>Athletes</h2>
    <ul>
        <li><strong>List all athletes</strong>
            <ul>
                <li><strong>GET</strong> <code>/api/athletes</code></li>
            </ul>
        </li>
        <li><strong>Create a new athlete</strong>
            <ul>
                <li><strong>POST</strong> <code>/api/athletes</code></li>
                <li><strong>Body:</strong>
                    <pre><code>{
    "name": "Athlete Name"
}</code></pre>
                </li>
            </ul>
        </li>
        <li><strong>Get a specific athlete</strong>
            <ul>
                <li><strong>GET</strong> <code>/api/athletes/{id}</code></li>
            </ul>
        </li>
        <li><strong>Update a specific athlete</strong>
            <ul>
                <li><strong>PUT</strong> <code>/api/athletes/{id}</code></li>
                <li><strong>Body:</strong>
                    <pre><code>{
    "name": "Updated Athlete Name"
}</code></pre>
                </li>
            </ul>
        </li>
        <li><strong>Delete a specific athlete</strong>
            <ul>
                <li><strong>DELETE</strong> <code>/api/athletes/{id}</code></li>
            </ul>
        </li>
    </ul>

    <h2>Movements</h2>
    <ul>
        <li><strong>List all movements</strong>
            <ul>
                <li><strong>GET</strong> <code>/api/movements</code></li>
            </ul>
        </li>
        <li><strong>Create a new movement</strong>
            <ul>
                <li><strong>POST</strong> <code>/api/movements</code></li>
                <li><strong>Body:</strong>
                    <pre><code>{
    "name": "Movement Name"
}</code></pre>
                </li>
            </ul>
        </li>
        <li><strong>Get a specific movement</strong>
            <ul>
                <li><strong>GET</strong> <code>/api/movements/{id}</code></li>
            </ul>
        </li>
        <li><strong>Update a specific movement</strong>
            <ul>
                <li><strong>PUT</strong> <code>/api/movements/{id}</code></li>
                <li><strong>Body:</strong>
                    <pre><code>{
    "name": "Updated Movement Name"
}</code></pre>
                </li>
            </ul>
        </li>
        <li><strong>Delete a specific movement</strong>
            <ul>
                <li><strong>DELETE</strong> <code>/api/movements/{id}</code></li>
            </ul>
        </li>
    </ul>

    <h2>Personal Records</h2>
    <ul>
        <li><strong>List all personal records</strong>
            <ul>
                <li><strong>GET</strong> <code>/api/personal_records</code></li>
            </ul>
        </li>
        <li><strong>Create a new personal record</strong>
            <ul>
                <li><strong>POST</strong> <code>/api/personal_records</code></li>
                <li><strong>Body:</strong>
                    <pre><code>{
    "athlete_id": 1,
    "movement_id": 1,
    "value": 150,
    "date": "2024-06-13"
}</code></pre>
                </li>
            </ul>
        </li>
        <li><strong>Get a specific personal record</strong>
            <ul>
                <li><strong>GET</strong> <code>/api/personal_records/{id}</code></li>
            </ul>
        </li>
        <li><strong>Update a specific personal record</strong>
            <ul>
                <li><strong>PUT</strong> <code>/api/personal_records/{id}</code></li>
                <li><strong>Body:</strong>
                    <pre><code>{
    "athlete_id": 1,
    "movement_id": 1,
    "value": 160,
    "date": "2024-06-14"
}</code></pre>
                </li>
            </ul>
        </li>
        <li><strong>Delete a specific personal record</strong>
            <ul>
                <li><strong>DELETE</strong> <code>/api/personal_records/{id}</code></li>
            </ul>
        </li>
    </ul>

    <h2>Ranking</h2>
    <ul>
        <li><strong>Get ranking for a specific movement</strong>
            <ul>
                <li><strong>GET</strong> <code>/api/ranking/{movementId}</code></li>
            </ul>
        </li>
    </ul>
</body>
</html>
