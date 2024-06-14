This section will detail all available endpoints, their methods, parameters, and examples.

<h1>API Endpoints</h1>
<h2>Ranking</h2>
   <br>
    <ul>
        <li><strong>Get ranking for a specific movement</strong>
            <ul>
                <li><strong>GET</strong> <code>/api/ranking/{movementId}</code></li>
            </ul>
        </li>
    </ul>
<br>
<h2>Athletes</h2>
<ul>
 <li><strong>List all athletes</strong>
<br>
            <ul>
                <li><strong>GET</strong> <code>/api/athletes</code></li>
            </ul>
 </li>
<br>
<br>
 <li><strong>Create a new athlete</strong>
<br>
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
<br>
            <ul>
                <li><strong>GET</strong> <code>/api/athletes/{id}</code></li>
            </ul>
        </li>
<br>
<br>
 <li><strong>Update a specific athlete</strong>
<br>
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
<br>
<br>
<h2>Movements</h2>
<br>
   <ul>
        <li><strong>List all movements</strong>
      <br>
            <ul>
                <li><strong>GET</strong> <code>/api/movements</code></li>
            </ul>
        </li>
<br>
        <li><strong>Create a new movement</strong>
      <br>
            <ul>
                <li><strong>POST</strong> <code>/api/movements</code></li>
<br>
                <li><strong>Body:</strong>
                    <pre><code>{
    "name": "Movement Name"
}</code></pre>
                </li>
            </ul>
        </li>
<br>
        <li><strong>Get a specific movement</strong>
            <ul>
                <li><strong>GET</strong> <code>/api/movements/{id}</code></li>
            </ul>
        </li>
<br>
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
<br>
        <li><strong>Delete a specific movement</strong>
            <ul>
                <li><strong>DELETE</strong> <code>/api/movements/{id}</code></li>
            </ul>
        </li>
<br>
    </ul>
<br>
<br>
<h2>Personal Records</h2>
  <br>
    <ul>
        <li><strong>List all personal records</strong>
            <ul>
                <li><strong>GET</strong> <code>/api/personal_records</code></li>
            </ul>
        </li>
<br>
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
<br>
        <li><strong>Get a specific personal record</strong>
         <br>
            <ul>
                <li><strong>GET</strong> <code>/api/personal_records/{id}</code></li>
            </ul>
        </li>
<br>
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
             <br>
            </ul>
        </li>
<br>
        <li><strong>Delete a specific personal record</strong>
            <ul>
                <li><strong>DELETE</strong> <code>/api/personal_records/{id}</code></li>
            </ul>
        </li>
<br>
    </ul>

  

