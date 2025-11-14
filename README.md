# Resume-Builder
Drag and Drop Resume Builder! 
Directions: Press on the skill cards on the left and drag them to the Resume categories on the right. You may add skill cards by typing in the blank and pressing add skill card. You are not required to use all skill cards in your resume. Once finished, press the button Print PDF and save the PDF. Then return to Edio to upload your completed resume. 
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Drag-and-Drop Resume Builder</title>
<style>
    body {
        font-family: Arial, sans-serif;
        margin: 0;
        padding: 0;
        background-color: #f8f9fa;
    }
    h1 {
        text-align: center;
        margin: 20px 0;
    }
    .container {
        display: flex;
        justify-content: space-between;
        padding: 20px;
        gap: 20px;
    }
    .column {
        background: #fff;
        padding: 15px;
        border-radius: 8px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        flex: 1;
    }
    .skills-list div {
        background-color: #d9f0f7;
        margin: 5px 0;
        padding: 10px;
        border-radius: 4px;
        cursor: grab;
    }
    .resume-section {
        border: 2px dashed #ccc;
        margin-bottom: 15px;
        padding: 10px;
    }
    .resume-section h3 {
        margin-top: 0;
    }
    .custom-inputs input {
        width: 100%;
        margin: 5px 0;
        padding: 8px;
    }
    .btn {
        display: inline-block;
        background-color: #28a745;
        color: #fff;
        padding: 10px 15px;
        border: none;
        border-radius: 4px;
        cursor: pointer;
        margin-top: 10px;
    }
</style>
</head>
<body>
<h1>Drag-and-Drop Resume Builder</h1>
<div class="container">
    <div class="column">
        <h2>Skill Cards</h2>
        <div class="skills-list" id="skillsList">
            <div draggable="true">Good at following directions</div>
            <div draggable="true">Works well with others</div>
            <div draggable="true">Pays attention to detail</div>
            <div draggable="true">Technology enthusiast</div>
            <div draggable="true">Writes neatly and clearly</div>
            <div draggable="true">Microsoft Office skills</div>
            <div draggable="true">Enjoys working out</div>
            <div draggable="true">Enjoys volunteering</div>
            <div draggable="true">Human personality</div>
            <div draggable="true">Likes to read</div>
            <div draggable="true">High school graduate</div>
            <div draggable="true">Honor Roll Student</div>
            <div draggable="true">Volunteered at Community Center</div>
            <div draggable="true">Helped with School Events</div>
        </div>
        <h3>Add Your Own Ideas:</h3>
        <div class="custom-inputs">
            <input type="text" placeholder="Type your idea here">
            <input type="text" placeholder="Type your idea here">
            <input type="text" placeholder="Type your idea here">
            <input type="text" placeholder="Type your idea here">
            <button class="btn" onclick="addCustomSkills()">Add Skills</button>
        </div>
    </div>
    <div class="column">
        <h2>Your Resume</h2>
        <div class="resume-section" id="skills"><h3>Skills</h3></div>
        <div class="resume-section" id="interests"><h3>Interests</h3></div>
        <div class="resume-section" id="education"><h3>Education</h3></div>
        <div class="resume-section" id="volunteer"><h3>Volunteer Work</h3></div>
        <button class="btn" onclick="downloadPDF()">Download as PDF</button>
    </div>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.jsdf.bundle.min.js</script>
<script>
    const skillsList = document.getElementById('skillsList');
    const sections = document.querySelectorAll('.resume-section');

    // Drag and Drop functionality
    skillsList.addEventListener('dragstart', e => {
        if (e.target.tagName === 'DIV') {
            e.dataTransfer.setData('text/plain', e.target.textContent);
        }
    });

    sections.forEach(section => {
        section.addEventListener('dragover', e => e.preventDefault());
        section.addEventListener('drop', e => {
            e.preventDefault();
            const text = e.dataTransfer.getData('text/plain');
            const newItem = document.createElement('div');
            newItem.textContent = text;
            section.appendChild(newItem);
        });
    });

    // Add custom skills
    function addCustomSkills() {
        const inputs = document.querySelectorAll('.custom-inputs input');
        inputs.forEach(input => {
            if (input.value.trim() !== '') {
                const newSkill = document.createElement('div');
                newSkill.textContent = input.value;
                newSkill.setAttribute('draggable', 'true');
                skillsList.appendChild(newSkill);
                input.value = '';
            }
        });
    }

    // Download as PDF
    function downloadPDF() {
        const element = document.querySelector('.column:last-child');
        html2pdf().from(element).save('resume.pdf');
    }
</script>
</body>
</html>
