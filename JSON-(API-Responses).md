# Jobs Index (GET /api/jobs)
```JavaScript 
{
  jobs: {
    "10": {
      id: "10",
      title: "Senior Front-End Engineer",
      company_id: "2",
      type: "Full-time",
      location: "San Francisco, CA",
      salary_estimate: "120000 - 190000",
      summary: "Looking for a senior full stack engineering to join our team ..."
    },
    "3": {
      id: "3",
      title: "Sewage Construction",
      company_id: "6",
      type: "Part-time",
      location: "San Francisco, CA",
      salary_estimate: "$30 - $35 / hour",
      summary: "Looking for ..."
    },
    "4": {
      id: "4",
      title: "Baby Sitter",
      company_id: "9",
      type: "Per Diem",
      location: "San Francisco, CA",
      salary_estimate: "$25 / hour",
      summary: "Looking for a..."
    }
  },
  companies: {
    "2": {
      id: "2",
      name: "Google",
      about: "...",
      website_url: "google.com"
    },
    "6": {
      id: "6",
      name: "Plumbers United",
      about: "...",
      website_url: "plumbers.com"
    },
    "9": {
      id: "9",
      name: "Nannies 4 Hire",
      about: "...",
      website_url: "nannies4hire.com"
    },
  }
}
```

# Job Show (GET api/jobs/:id)
```JavaScript
{
  job: {
    "10": {
      id: "10",
      title: "Senior Front-End Engineer",
      company_id: "2",
      type: "Full-time",
      location: "San Francisco, CA",
      salary_estimate: "120000 - 190000",
      summary: "Looking for a senior full stack engineering to join our team ...",
      experience: "Senior",
      responsibilities: "Create UX/UI, Work with a team structure, etc",
      qualifications: "Bachelor’s degree in Computer Science or equivalent, etc",
      recruiter_id: "1",
    }
  },
  company: {
    "2": {
      id: "2",
      name: "Google",
      about: "...",
      website_url: "google.com"
    }
  }
}
```