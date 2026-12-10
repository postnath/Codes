# 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>User Information Explorer</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f4f8;
      padding: 20px;
      text-align: center;
      margin: 0;
    }
    .container {
      max-width: 900px;
      margin: auto;
    }
    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      align-items: center;
      margin-top: 16px;
    }
    button {
      background: #2563eb;
      color: white;
      padding: 12px 22px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      font-size: 14px;
    }
    button:hover {
      background: #1d4ed8;
    }
    input[type="search"],
    select {
      padding: 11px 14px;
      border: 1px solid #cbd5e1;
      border-radius: 5px;
      font-size: 14px;
      background: white;
      min-width: 200px;
    }
    .status-text {
      margin-top: 16px;
      color: #475569;
      font-size: 14px;
    }
    #userContainer {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 15px;
      margin-top: 20px;
    }
    .user-card {
      background: white;
      padding: 15px;
      border-radius: 8px;
      text-align: left;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.12);
    }
    .user-card h3 {
      margin-top: 0;
      margin-bottom: 8px;
    }
    .user-card p {
      margin: 5px 0;
      font-size: 14px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>User Information Explorer</h1>
    <p>Retrieve user information using a third-party API.</p>

    <div class="controls">
      <button type="button" onclick="loadUsers()">Load Users</button>
      <input
        type="search"
        id="nameSearch"
        placeholder="Search by name..."
        aria-label="Search user by name"
        oninput="applyFilters()"
      />
      <select
        id="cityFilter"
        aria-label="Filter users by city"
        onchange="applyFilters()"
      >
        <option value="">All Cities</option>
      </select>
    </div>

    <div id="statusText" class="status-text"></div>
    <div id="userContainer"></div>
  </div>

  <script>
    let allUsers = [];

    async function loadUsers() {
      const container = document.getElementById("userContainer");
      const statusText = document.getElementById("statusText");
      container.innerHTML = "";
      statusText.textContent = "Loading users...";

      try {
        const response = await fetch("https://jsonplaceholder.typicode.com/users");
        if (!response.ok) {
          throw new Error("API request failed.");
        }

        allUsers = await response.json();
        populateCityFilter(allUsers);
        applyFilters();
      } catch (error) {
        statusText.textContent = "";
        container.innerHTML = "Error: " + error.message;
      }
    }

    function populateCityFilter(users) {
      const cityFilter = document.getElementById("cityFilter");
      const previousCity = cityFilter.value;
      const cities = [...new Set(users.map((user) => user.address.city))].sort();

      cityFilter.innerHTML = '<option value="">All Cities</option>';
      cities.forEach((city) => {
        const option = document.createElement("option");
        option.value = city;
        option.textContent = city;
        cityFilter.appendChild(option);
      });

      if (cities.includes(previousCity)) {
        cityFilter.value = previousCity;
      }
    }

    function applyFilters() {
      const searchQuery = document
        .getElementById("nameSearch")
        .value.trim()
        .toLowerCase();
      const selectedCity = document.getElementById("cityFilter").value;

      const filteredUsers = allUsers.filter((user) => {
        const matchesName = user.name.toLowerCase().includes(searchQuery);
        const matchesCity = !selectedCity || user.address.city === selectedCity;
        return matchesName && matchesCity;
      });

      renderUsers(filteredUsers);
    }

    function renderUsers(users) {
      const container = document.getElementById("userContainer");
      const statusText = document.getElementById("statusText");
      container.innerHTML = "";

      if (allUsers.length === 0) {
        statusText.textContent = "";
        return;
      }

      statusText.textContent = `Showing ${users.length} of ${allUsers.length} users`;

      if (users.length === 0) {
        container.innerHTML = "<p>No matching users found.</p>";
        return;
      }

      users.forEach((user) => {
        const card = document.createElement("div");
        card.className = "user-card";
        card.innerHTML = `
          <h3>${user.name}</h3>
          <p><strong>Email:</strong> ${user.email}</p>
          <p><strong>Username:</strong> ${user.username}</p>
          <p><strong>City:</strong> ${user.address.city}</p>
          <p><strong>Company:</strong> ${user.company.name}</p>
        `;
        container.appendChild(card);
      });
    }
  </script>
</body>
</html>
