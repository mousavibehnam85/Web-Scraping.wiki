Welcome to the Web-Scraping wiki!

Welcome to the Web-Scraping wiki!

# Building a Simple Web Scraper

    #beautiful soup library
    import requests
    from bs4 import BeautifulSoup

    #url of the website
    url = 'http://quotes.toscrape.com'

    #send a get request to the website
    response=requests.get(url)

    #Sparse the HTML content of the page
    soup=BeautifulSoup(response.text,'html.parser')

    #Extract quotes and authors
    quotes = soup.find_all('span', class_='text')
    authors = soup.find_all('small', class_='author')
    for quote, author in zip(quotes, authors):
             print(f"{quote.get_text()} - {author.get_text()}")

<img width="1011" alt="Screen Shot 2024-01-13 at 8 39 10 PM" src="https://github.com/mousavibehnam85/Web-Scraping/assets/154640858/7fcda1f9-24b0-40da-ace9-38cd2289ecde">
