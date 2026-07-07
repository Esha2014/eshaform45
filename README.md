<!DOCTYPE html>
<html>
  <head>
    <title>Form in HTML</title>
  </head>
  <body style="background-color: lightblue;">
    <h1 style="color: purple;">Green Valley School</h1>
    <h2 style="color: darkblue;">Student Club Registration Form</h2>

    <fieldset style="border: dashed;">
      <legend><h2>INFO Regarding School Clubs</h2></legend>
      <h3>Introduction</h3>
      <p style="font-weight: bold; font-size: 18px;">
        Welcome to Green Valley School's Co-Curricular Club Program! We encourage every student to participate in activities that help develop confidence, leadership, creativity, teamwork, and new skills. Please complete this form carefully. You may select up to three clubs in order of your preference. Final placement will be decided by the school administration and the Headmistress based on available seats, your interests, and the school's requirements. Students will be assigned to only one club for the academic year. Once selected, regular attendance is expected.
      </p>
    </fieldset>

    <h2>Fill The Form</h2>
    <form>
      <label>Your full name</label>
      <input type="text" name="text" /><br /><br />

      <label>Father's/Guardian's Name</label>
      <input type="text" name="father_name" /><br /><br />

      <label>Student ID</label>
      <input type="text" name="student_ID" /><br /><br />

      <label>Date of Birth</label>
      <input type="date" name="date_of_birth" /><br /><br />

      <label>Gender</label><br /><br />
      <input type="radio" name="gender" value="Male" /> Male
      <input type="radio" name="gender" value="Female" /> Female<br /><br />

      <label>Age</label>
      <input type="number" name="age" /><br /><br />

      <label>Roll Number</label>
      <input type="number" name="roll_number" /><br /><br />

      <label>Email Address</label>
      <input type="email" name="email" /><br /><br />

      <label>Parent/Guardian Contact Number</label>
      <input type="tel" name="contact" /><br /><br />

      <input type="submit" value="Checking the Filled Form" />

      <h2>Choose Your Class</h2>
      <select>
        <option>Class 6</option>
        <option>Class 7</option>
        <option>Class 8</option>
        <option>Class 9</option>
        <option>Class 10</option>
      </select>

      <h2>Which Branch You Are From</h2>
      <select>
        <option>Gulshan-e-Iqbal Campus</option>
        <option>North Nazimabad Campus</option>
        <option>DHA Campus</option>
        <option>Federal B Area Campus</option>
        <option>Clifton Branch</option>
      </select>

      <h2>Choose Your Clubs</h2>
      <h3 style="color: green;">Kindly Choose ONE Club From Each Category</h3>

      <h3>🌍 Language Clubs</h3>
      <input type="checkbox" name="club" value="English Language Club" onclick="showClubs()" /> English Language Club<br /><br />
      <input type="checkbox" name="club" value="Urdu Language Club" onclick="showClubs()" /> Urdu Language Club<br /><br />
      <input type="checkbox" name="club" value="Arabic Language Club" onclick="showClubs()" /> Arabic Language Club<br /><br />
      <input type="checkbox" name="club" value="French Language Club" onclick="showClubs()" /> French Language Club<br /><br />
      <input type="checkbox" name="club" value="Chinese Language Club" onclick="showClubs()" /> Chinese Language Club<br /><br />
      <input type="checkbox" name="club" value="Turkish Language Club" onclick="showClubs()" /> Turkish Language Club<br /><br />

      <h3>🎓 Academic & Technology Clubs</h3>
      <input type="checkbox" name="club" value="Mathematics Club" onclick="showClubs()" /> Mathematics Club<br /><br />
      <input type="checkbox" name="club" value="Science Club" onclick="showClubs()" /> Science Club<br /><br />
      <input type="checkbox" name="club" value="Computer & Coding Club" onclick="showClubs()" /> Computer & Coding Club<br /><br />
      <input type="checkbox" name="club" value="Robotics Club" onclick="showClubs()" /> Robotics Club<br /><br />
      <input type="checkbox" name="club" value="Debate & Public Speaking Club" onclick="showClubs()" /> Debate & Public Speaking Club<br /><br />
      <input type="checkbox" name="club" value="Creative Writing Club" onclick="showClubs()" /> Creative Writing Club<br /><br />
      <input type="checkbox" name="club" value="Chess Club" onclick="showClubs()" /> Chess Club<br /><br />

      <h3>🎨 Sports & Creative Clubs</h3>
      <input type="checkbox" name="club" value="Football Club" onclick="showClubs()" /> Football Club<br /><br />
      <input type="checkbox" name="club" value="Cricket Club" onclick="showClubs()" /> Cricket Club<br /><br />
      <input type="checkbox" name="club" value="Basketball Club" onclick="showClubs()" /> Basketball Club<br /><br />
      <input type="checkbox" name="club" value="Badminton Club" onclick="showClubs()" /> Badminton Club<br /><br />
      <input type="checkbox" name="club" value="Martial Arts Club" onclick="showClubs()" /> Martial Arts Club<br /><br />
      <input type="checkbox" name="club" value="Art & Painting Club" onclick="showClubs()" /> Art & Painting Club<br /><br />
      <input type="checkbox" name="club" value="Music Club" onclick="showClubs()" /> Music Club<br /><br />
      <input type="checkbox" name="club" value="Drama & Theatre Club" onclick="showClubs()" /> Drama & Theatre Club<br /><br />
      <input type="checkbox" name="club" value="Photography Club" onclick="showClubs()" /> Photography Club<br /><br />
      <input type="checkbox" name="club" value="Environmental Club" onclick="showClubs()" /> Environmental Club<br /><br />

      <h2 style="color: darkblue;">Declaration</h2>
      <input type="checkbox" name="declaration" value="true" /> I confirm that all the information provided is true and correct.<br /><br />
      <input type="checkbox" name="declaration" value="true" /> I understand that I may select clubs based on my preferences, but the school administration will assign me to only one club.<br /><br />
    </form>

    <fieldset style="border: dashed;">
      <legend><h2>Your Selected Clubs</h2></legend>
      <h2>🌍 Language Clubs</h2>
      <p id="languageClubs">No club selected.</p>
      <h2>🎓 Academic & Technology Clubs</h2>
      <p id="academicClubs">No club selected.</p>
      <h2>🎨 Sports & Creative Clubs</h2>
      <p id="sportsClubs">No club selected.</p>
    </fieldset>

    <h2>Thank YOU For Filling The Form</h2>
    <p>
      Thank you for completing the Green Valley School Club Registration Form.
      Your application will be reviewed by the school administration.
      You will be informed about your club placement after the selection process.
    </p>

    <h3>Needed Help</h3>
    <p style="font-size: 20px; font-weight: bold; color: purple;">
      <i>If you have any problems, you can reach us by calling</i>
    </p>

    <input type="radio" name="neededHelp" value="yes" onclick="showNumbers()" /> Yes
    <input type="radio" name="neededHelp" value="no" onclick="hideNumbers()" /> No<br /><br />

    <div id="phoneNumbers" style="display: none;">
      <label>School Contact Numbers</label>
      <select>
        <option>+92 300 1234567 (Main Office) THESE CONTACT NUMBERS ARE NOT REAL</option>
        <option>+92 321 9876543 (Admissions Office) THESE CONTACT NUMBERS ARE NOT REAL</option>
        <option>+92 333 4567890 (Student Affairs) THESE CONTACT NUMBERS ARE NOT REAL
</option>
      </select>
    </div>

    <script>
      function showClubs() {
        let clubs = document.getElementsByName("club");
        let language = [];
        let academic = [];
        let sports = [];

        for (let i = 0; i < clubs.length; i++) {
          if (clubs[i].checked) {
            if (clubs[i].value.includes("Language Club")) {
              language.push(clubs[i].value);
            } else if (
              clubs[i].value.includes("Mathematics Club") ||
              clubs[i].value.includes("Science Club") ||
              clubs[i].value.includes("Computer & Coding Club") ||
              clubs[i].value.includes("Robotics Club") ||
              clubs[i].value.includes("Debate & Public Speaking Club") ||
              clubs[i].value.includes("Creative Writing Club") ||
              clubs[i].value.includes("Chess Club")
            ) {
              academic.push(clubs[i].value);
            } else {
              sports.push(clubs[i].value);
            }
          }
        }

        document.getElementById("languageClubs").innerHTML =
          language.length ? language.join("<br>") : "No club selected.";
        document.getElementById("academicClubs").innerHTML =
          academic.length ? academic.join("<br>") : "No club selected.";
        document.getElementById("sportsClubs").innerHTML =
          sports.length ? sports.join("<br>") : "No club selected.";
      }

      function showNumbers() {
        document.getElementById("phoneNumbers").style.display = "block";
      }

      function hideNumbers() {
        document.getElementById("phoneNumbers").style.display = "none";
      }
    </script>
    <input type="submit" value="Submit Form" />
  </body>
</html>
