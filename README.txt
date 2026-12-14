SQUAD 2 TECH CONNECT — BIT-CT I-AI

The index.html file is the mobile-friendly Squad 2 digital exhibition website.
It includes all 12 member names, animated computer-themed visuals, search, filters,
uploaded/coming-soon statuses, work counters, and an about section.

To add a PDF manually:
1. Upload the PDF to the infographics folder in your GitHub repository.
2. Edit index.html and find const MEMBERS = [.
3. Add the file path to the matching member's link, for example:
   link: "infographics/mondejar-janel.pdf"
4. Commit the changes. GitHub Pages republishes the website.

IMPORTANT: This package does not yet contain the public upload form or secure admin
moderation system. Those need an external upload/storage service and protected admin
authentication. Do not put passwords or secret keys in the public index.html file.
