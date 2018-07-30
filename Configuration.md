To use the DLSP, you need:
* A computer to run the server code (`main.py`) with MySQL installed and configured

With that, let's head to the computer. Fire up your text editor of choice (Sublime Text 3 for the win!), and open up `main.py`. We need to configure it. Open the "Replace" dialog and in the "to replace" box, type `{username}` and in the "replace with" box, type your MySQL username. Open it again, but this time, replace `{username}` with `{password}` and your MySQL username with your MySQL password. That's the configuration.

To run the DLSP, open a terminal window and navigate to your directory housing the files in the repository. Type `python3 main.py PORT_TO_RUN_ON`, `PORT_TO_RUN_ON` being an actual port (I use 8002). Open a web browser and point it to `YOUR_COMPUTERS_IP:PORT_TO_RUN_ON` and you should see DLSP without any content.

To add to the server, currently the only way is with SQL. I'm using Sequel Pro on macOS High Sierra to open a table with the books (`books.sql`). Next, I'll add each book to the system with titles and authors. Download the covers from Amazon (from a page like [this](https://www.amazon.com/Steve-Jobs-Walter-Isaacson-ebook/dp/B004W2UBYW/ref=sr_1_4?ie=UTF8&qid=1532929177&sr=8-4&keywords=steve+jobs)) by right-clicking on the image and saving it. These covers need to saved in `static/covers/` The way the DLSP ties books and covers together is by the MySQL table `id` column. For example, if the entry for id 1 is `1 | Steve Jobs | Walter Isaacson`, then `1.jpg` is the book's cover.

Restart the server and _Voila!_ A functioning catalog for your books!