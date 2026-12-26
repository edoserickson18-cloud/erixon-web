# ERIXON Web
Classroom storefront using HTML, CSS, JavaScript and Nginx. Search eight products, choose sizes and test the in-memory shopping bag. Refresh clears it. Static sample data from ERIXON. No accounts, live MySQL, checkout or payments.

Run Docker from this directory.

    docker build -t erixon-web .
    docker run -d --name erixon -p 8080:80 erixon-web

Open http://localhost:8080 and try adding a shirt.
