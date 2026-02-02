# Resume-Builder
Drag and Drop Resume Builder! 
Directions: Press on the skill cards on the left and drag them to the Resume categories on the right. You may add skill cards by typing in the blank and pressing add skill card. You are not required to use all skill cards in your resume. Once finished, press the button Print PDF and save the PDF. Then return to Edio to upload your completed resume. 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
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

  /* --- Optional helpers for clean PDF capture --- */
  #exportArea { overflow: visible; } /* ensure nothing is clipped */
  #exportArea.for-pdf, #exportArea.for-pdf * {
    box-shadow: none !important;
    text-shadow: none !important;
  }
</style>

<!-- ✅ Correct html2pdf bundle (includes html2canvas + jsPDF) -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"
        integrity="sha512-GsLlZN/3F2ErC5ifS5QtgpiJtWd43JWSuIgh7mbzZ8zBps+dvLusV+eNQATqgA/HdeKFVgA5v3S/cIrLF7QnIg=="
        crossorigin="anonymous" referrerpolicy="no-referrer"></script>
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
      <input type="text" placeholder="Type your idea here" />
      <input type="text" placeholder="Type your idea here" />
      <input type="text" placeholder="Type your idea here" />
      <input type="text" placeholder="Type your idea here" />
      <button class="btn" onclick="addCustomSkills()">Add Skills</button>
    </div>
  </div>

  <!-- ✔️ Added id="exportArea" so the PDF code knows what to capture -->
  <div class="column" id="exportArea">
    <h2>Your Resume</h2>
    <div class="resume-section" id="skills"><h3>Skills</h3></div>
    <div class="resume-section" id="interests"><h3>Interests</h3></div>
    <div class="resume-section" id="education"><h3>Education</h3></div>
    <div class="resume-section" id="volunteer"><h3>Volunteer Work</h3></div>
    <!-- ✔️ Added id="downloadBtn" (optional, for nicer UX during generation) -->
    <button class="btn" id="downloadBtn" onclick="downloadPDF()">Download as PDF</button>
  </div>
</div>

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

  /* ====== PDF: Snapshot + Multi-page Slicing (replaces old html2pdf().from(...).save()) ====== */

  // (Optional) wait until images inside the export area are loaded
  function waitForImages(root) {
    const imgs = Array.from(root.querySelectorAll('img'));
    if (imgs.length === 0) return Promise.resolve();
    return Promise.all(
      imgs.map(img => img.complete ? Promise.resolve()
        : new Promise(res => { img.onload = img.onerror = res; }))
    );
  }

  async function downloadPDF() {
    const exportEl = document.getElementById('exportArea');
    const btn = document.getElementById('downloadBtn');

    // Fallback to print dialog if the bundle didn't load
    const hasH2C = typeof window.html2canvas !== 'undefined';
    const hasJsPDF = window.jspdf && window.jspdf.jsPDF;
    if (!hasH2C || !hasJsPDF) {
      try { window.print(); } catch {}
      return;
    }

    // Optional: UX while generating
    const original = btn ? btn.textContent : null;
    if (btn) { btn.textContent = 'Generating PDF...'; btn.disabled = true; }

    // Ensure final layout is painted before snapshot
    exportEl.classList.add('for-pdf');
    await waitForImages(exportEl);
    if (document.fonts && document.fonts.ready) {
      try { await document.fonts.ready; } catch {}
    }
    await new Promise(r => requestAnimationFrame(r));

    try {
      // High-quality canvas snapshot
      const scale = Math.min(2, window.devicePixelRatio || 1.5);
      const canvas = await window.html2canvas(exportEl, {
        scale,
        backgroundColor: '#ffffff',
        useCORS: true,
        allowTaint: false,
        logging: false
      });

      const imgData = canvas.toDataURL('image/jpeg', 0.96);

      // Setup jsPDF (A4 portrait)
      const { jsPDF } = window.jspdf;
      const pdf = new jsPDF('p', 'mm', 'a4');

      const pageWidth = pdf.internal.pageSize.getWidth();   // ~210mm
      const pageHeight = pdf.internal.pageSize.getHeight(); // ~297mm
      const margin = 10;                                    // mm margins
      const usableWidth = pageWidth - margin * 2;
      const usableHeight = pageHeight - margin * 2;

      // Relate canvas px to PDF mm
      const imgWidthPx = canvas.width;
      const imgHeightPx = canvas.height;
      const pxPerMm = imgWidthPx / usableWidth;           // px per 1mm (fit-to-width)
      const pageUsableHeightPx = Math.floor(usableHeight * pxPerMm);

      // If it fits on one page → single add; else slice across pages
      if (imgHeightPx <= pageUsableHeightPx) {
        const imgHeightMm = imgHeightPx / pxPerMm;
        pdf.addImage(imgData, 'JPEG', margin, margin, usableWidth, imgHeightMm);
      } else {
        let sY = 0;
        let pageIndex = 0;

        while (sY < imgHeightPx) {
          const sliceHeightPx = Math.min(pageUsableHeightPx, imgHeightPx - sY);

          // Canvas for the current slice
          const pageCanvas = document.createElement('canvas');
          pageCanvas.width = imgWidthPx;
          pageCanvas.height = sliceHeightPx;

          const ctx = pageCanvas.getContext('2d');
          ctx.imageSmoothingEnabled = true;
          ctx.imageSmoothingQuality = 'high';

          // Copy slice from the full canvas
          ctx.drawImage(
            canvas,
            0, sY, imgWidthPx, sliceHeightPx,  // source rect in full canvas
            0, 0, imgWidthPx, sliceHeightPx    // destination rect in page canvas
          );

          const pageImgData = pageCanvas.toDataURL('image/jpeg', 0.96);
          const sliceHeightMm = sliceHeightPx / pxPerMm;

          if (pageIndex > 0) pdf.addPage();
          pdf.addImage(pageImgData, 'JPEG', margin, margin, usableWidth, sliceHeightMm);

          sY += sliceHeightPx;
          pageIndex++;
        }
      }

      pdf.save('resume.pdf');
    } catch (err) {
      console.error('PDF generation failed:', err);
      // Graceful fallback
      try { window.print(); } catch {}
    } finally {
      exportEl.classList.remove('for-pdf');
      if (btn && original !== null) { btn.textContent = original; btn.disabled = false; }
    }
  }
</script>
</body>
</html>
