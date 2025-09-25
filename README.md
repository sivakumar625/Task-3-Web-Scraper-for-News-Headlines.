# Task-3-Web-Scraper-for-News-Headlines.

1.Import libraries – You’ll need requests (to fetch webpage content) and BeautifulSoup from bs4 (to parse HTML).
2.Fetch the webpage – Use requests.get("URL") to download the HTML of a news website.
3.Parse the HTML – Create a BeautifulSoup object, e.g., soup = BeautifulSoup(response.text, "html.parser").
4.Find headlines – Look for headline tags such as <h2> or <title> using soup.find_all("h2"). Each website may use different tags or classes.
5.Extract text – Loop through the results and use .get_text() to cleanly extract the text of each headline.
6.Save to a file – Open a .txt file in write mode and save all headlines using Python’s file handling.
