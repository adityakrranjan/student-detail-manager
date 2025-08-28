<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Student Detail Manager (Secure)</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      margin: 0;
      padding: 0;
      background: linear-gradient(135deg, #6a11cb, #2575fc);
      color: #333;
    }

    header {
      text-align: center;
      padding: 20px;
      color: white;
    }

    .container {
      width: 80%;
      margin: auto;
      margin-top: 20px;
    }

    .form-box {
      background: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0px 6px 20px rgba(0, 0, 0, 0.15);
      margin-bottom: 20px;
    }

    .form-box input, .form-box select {
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border-radius: 8px;
      border: 1px solid #ddd;
    }

    .form-box button {
      background: #2575fc;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: 0.3s;
      margin-top: 5px;
    }

    .form-box button:hover {
      background: #6a11cb;
    }

    #successMessage {
      display: none;
      color: green;
      font-weight: bold;
      margin-top: 10px;
      text-align: center;
      background: #d4f8d4;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid green;
    }

    .student-list {
      display: none; /* hidden until password correct */
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 15px;
    }

    .student-card {
      background: white;
      border-radius: 12px;
      padding: 15px;
      text-align: center;
      box-shadow: 0px 5px 15px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }

    .student-card:hover {
      transform: scale(1.05);
    }

    .student-card h3 {
      margin: 5px 0;
      color: #2575fc;
    }

    .student-card p {
      margin: 4px 0;
    }

    .student-card embed {
      margin-top: 10px;
      width: 100%;
      height: 150px;
      border: 1px solid #ccc;
      border-radius: 8px;
    }

    .delete-btn {
      margin-top: 10px;
      background: red;
      color: white;
      padding: 6px 12px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
    }

    footer {
      margin-top: 30px;
      text-align: center;
      font-weight: bold;
      color: white;
      background: rgba(0, 0, 0, 0.3);
      padding: 15px;
      border-top: 2px solid white;
      letter-spacing: 2px;
    }
  </style>
</head>
<body>

  <header>
    <h1>🎓 Student Detail Manager (Password Protected)</h1>
    <p>Add and view student details securely!</p>
  </header>

  <div class="container">
    <div class="form-box">
      <h2>Add Student</h2>
      <input type="text" id="name" placeholder="Enter Name">
      <input type="number" id="age" placeholder="Enter Age">
      <input type="text" id="course" placeholder="Enter Course">

      <select id="gender">
        <option value="" disabled selected>Choose Gender</option>
        <option value="Male">Male</option>
        <option value="Female">Female</option>
        <option value="Other">Other</option>
      </select>

      <select id="income">
        <option value="" disabled selected>Choose Income</option>
        <option value="Less than 1 Lakh">Less than 1 Lakh</option>
        <option value="More than 1 Lakh">More than 1 Lakh</option>
      </select>

      <label><b>Upload Income Certificate (PDF only):</b></label>
      <input type="file" id="certificate" accept="application/pdf">

      <button onclick="addStudent()">Add Student</button>
      <button onclick="askPassword()">View Students</button>

      <p id="successMessage">✅ Submit Successful!</p>
    </div>

    <h2 style="color:white;">Student List</h2>
    <div class="student-list" id="studentList"></div>
  </div>

  <footer>
    CREATED BY ADITYA RAI
  </footer>

  <script>
    const PASSWORD = "829290";

    function addStudent() {
      let name = document.getElementById("name").value.trim();
      let age = document.getElementById("age").value;
      let course = document.getElementById("course").value;
      let gender = document.getElementById("gender").value;
      let income = document.getElementById("income").value;
      let certificateFile = document.getElementById("certificate").files[0];

      if (name && age && course && gender && income && certificateFile) {
        let reader = new FileReader();
        reader.onload = function(e) {
          let fileURL = e.target.result;

          let student = {
            name,
            age,
            course,
            gender,
            income,
            certificate: fileURL
          };

          // Save student by name
          localStorage.setItem("student_" + name, JSON.stringify(student));

          showMessage("✅ Student Added Successfully!");
          clearForm();
        };
        reader.readAsDataURL(certificateFile);
      } else {
        alert("⚠️ Please fill all fields and upload a PDF certificate!");
      }
    }

    function clearForm() {
      document.getElementById("name").value = "";
      document.getElementById("age").value = "";
      document.getElementById("course").value = "";
      document.getElementById("gender").value = "";
      document.getElementById("income").value = "";
      document.getElementById("certificate").value = "";
    }

    function showMessage(msg) {
      let successMsg = document.getElementById("successMessage");
      successMsg.style.display = "block";
      successMsg.innerText = msg;
      setTimeout(() => {
        successMsg.style.display = "none";
      }, 3000);
    }

    function askPassword() {
      let enteredPass = prompt("🔑 Enter Password to view student details:");
      if (enteredPass === PASSWORD) {
        loadStudents();
      } else {
        alert("❌ Wrong Password!");
      }
    }

    function loadStudents() {
      let studentList = document.getElementById("studentList");
      studentList.style.display = "grid";
      studentList.innerHTML = "";

      for (let key in localStorage) {
        if (key.startsWith("student_")) {
          let student = JSON.parse(localStorage.getItem(key));
          let studentCard = document.createElement("div");
          studentCard.classList.add("student-card");

          studentCard.innerHTML = `
            <h3>${student.name}</h3>
            <p>Age: ${student.age}</p>
            <p>Course: ${student.course}</p>
            <p>Gender: ${student.gender}</p>
            <p>Income: ${student.income}</p>
            <embed src="${student.certificate}" type="application/pdf">
            <br>
            <button class="delete-btn" onclick="deleteStudent('${key}')">Delete</button>
          `;
          studentList.appendChild(studentCard);
        }
      }
    }

    function deleteStudent(key) {
      localStorage.removeItem(key);
      loadStudents();
    }
  </script>

</body>
</html>
