// Smooth scroll to sections
function scrollToSection(sectionId) {
  const element = document.getElementById(sectionId);
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' });
  }
}
// Search functionality
function searchPortfolio() {
  const searchInput = document.getElementById('searchInput').value.toLowerCase();
  const resultsDiv = document.getElementById('searchResults');
  const resultsText = document.getElementById('resultsText');
  
  // Search data
  const searchData = {
    'skills': 'Found in My Skills section - HTML, CSS, JavaScript, Football, Painting, Problem Solving, Teamwork, Leadership',
    'projects': 'Found in My Projects section - Portfolio Website, School Science Project, Football Team Captain',
    'contact': 'Found in Contact Me section - Email, Phone, Location, Social Media links',
    'goals': 'Found in My Goals section - Master web development, Become a doctor, Help others',
    'achievements': 'Found in My Achievements section - School Sports Award, Academic Excellence, Art Competition, Web Development',
    'about': 'Found in About Me section - I like football, studying, and want to become a doctor',
    'hobbies': 'Found in My Hobbies section - Football, Reading, Painting',
    'football': 'Mentioned in Hobbies, Projects, and Skills sections',
    'painting': 'Mentioned in Hobbies and Skills sections',
    'doctor': 'My future goal - to become a doctor and help others',
    'web development': 'Found in Skills and Projects sections - HTML, CSS, JavaScript'
  };
  
  if (searchInput === '') {
    resultsDiv.style.display = 'none';
    return;
  }
  
  let found = false;
  let resultHTML = '';
  
  for (let key in searchData) {
    if (key.includes(searchInput) || searchData[key].toLowerCase().includes(searchInput)) {
      resultHTML += '<p>✅ ' + searchData[key] + '</p>';
      found = true;
    }
  }
  
  if (found) {
    resultsText.innerHTML = resultHTML;
  } else {
    resultsText.innerHTML = '❌ No results found for "' + searchInput + '". Try searching for: skills, projects, contact, goals, achievements, hobbies, football, painting, doctor, or web development.';
  }
  
  resultsDiv.style.display = 'block';
}

// Clear search results
function clearSearch() {
  document.getElementById('searchInput').value = '';
  document.getElementById('searchResults').style.display = 'none';
}

// Allow Enter key to search
document.addEventListener('DOMContentLoaded', function() {
  document.getElementById('searchInput').addEventListener('keypress', function(event) {
    if (event.key === 'Enter') {
      searchPortfolio();
    }
  });
});
// Array of beautiful colors
const colors = [
  '#e3f2fd',  // Light Blue
  '#fff9c4',  // Yellow
  '#f8bbd0',  // Pink
  '#c8e6c9',  // Green
  '#ffccbc',  // Orange
  '#f0f4c3',  // Light Green
  '#ffe0b2',  // Light Orange
  '#f1f8e9',  // Very Light Green
  '#fce4ec',  // Light Pink
];

let currentColorIndex = 0;

// Function to change background color
function changeBackgroundColor() {
  document.body.style.backgroundColor = colors[currentColorIndex];
  currentColorIndex = (currentColorIndex + 1) % colors.length;
}

// Change color every 8 seconds automatically
setInterval(changeBackgroundColor, 8000);

// Optional: Also change color when user scrolls
window.addEventListener('scroll', function() {
  // Change color every time user scrolls 300 pixels
  if (window.scrollY % 300 === 0) {
    changeBackgroundColor();
  }
});
// Animate skill bars when they come into view
function animateSkillBars() {
  const skillBars = document.querySelectorAll('.skill-bar');
  
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const width = entry.target.getAttribute('data-width');
        entry.target.style.width = width;
        observer.unobserve(entry.target);
      }
    });
  });
  
  skillBars.forEach(bar => {
    observer.observe(bar);
  });
}

// Run animation when page loads
document.addEventListener('DOMContentLoaded', animateSkillBars);