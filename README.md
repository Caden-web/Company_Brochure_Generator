Company Brochure Generator

A Jupyter Notebook-based tool that automatically generates professional company brochures using AI. This project leverages the OpenAI API to create high-quality brochure content and BeautifulSoup to extract company information from their websites.

Features

- Automatic Content Generation: Generate engaging brochure text for companies using GPT-powered AI.

- Web Scraping Integration: Retrieve company details like mission, products, and services directly from their website using BeautifulSoup.

- Jupyter Notebook Friendly: Fully implemented in a notebook environment for easy experimentation and iteration.

- Customizable: Adjust prompts and styling to fit different industries or brochure formats.


Installation

Clone the repository:

git clone https://github.com/yourusername/company-brochure-generator.git
cd company-brochure-generator


Install required packages:

pip install -r requirements.txt


Ensure you have an OpenAI API key and set it as an environment variable:

export OPENAI_API_KEY="your_api_key_here"

Usage

Open the Jupyter Notebook:

jupyter notebook


Run the notebook cells sequentially:

Enter the company website URL.

Scrape relevant information using BeautifulSoup.

Generate brochure content via OpenAI API.

Export or copy the generated brochure content to your preferred format.

Example
company_url = "https://examplecompany.com"
company_info = scrape_company_info(company_url)
brochure_text = generate_brochure(company_info)
print(brochure_text)

Requirements

Python 3.10+

Jupyter Notebook

OpenAI Python SDK

BeautifulSoup (bs4)

Requests (requests)

Notes

Make sure the company website is accessible and properly structured for BeautifulSoup scraping.

API usage may incur costs depending on your OpenAI plan.
