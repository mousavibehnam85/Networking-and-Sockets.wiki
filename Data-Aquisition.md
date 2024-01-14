# We get data and present the data after reading it

# Web scraping

     import requests

     def fetch_country_data():
         # API endpoint to fetch country data (Example: REST Countries API)
         api_url = "https://restcountries.com/v3.1/all"

         # Fetch data from the API
         response = requests.get(api_url)

         if response.status_code == 200: # checks the HTTP status code returned by the request made to the API. 
# In HTTP, a status code of 200 indicates a successful response....it is the attribute of response object
        
             countries = response.json()#code snippet is used to convert the response content (which is typically in JSON format) into a Python dictionary
             return countries
         else:
             print("Failed to fetch data. Status code:", response.status_code)
             return None

     def display_basic_info(countries):
         if countries:
             print("Total countries retrieved:", len(countries))
             print("\nSample country information:")
             for i in range(5):  # Display information for the first 5 countries as an example
                 country = countries[i]
                 print(f"Country Name: {country['name']['common']}")#common' key is used to access the common or commonly used name of the country
                 print(f"Capital: {country['capital'][0]}") #[0] index indicates that you want to retrieve the first capital from the list.
                 print(f"Population: {country['population']}")
                 print("--------------")
         else:
             print("No country data available.")

     # Fetch country data
     country_data = fetch_country_data()

     # Display basic information about the retrieved countries
     display_basic_info(country_data)

<img width="1017" alt="Screen Shot 2024-01-14 at 3 54 37 PM" src="https://github.com/mousavibehnam85/Networking-and-Sockets/assets/154640858/c28e78c0-3a79-4f8a-8f28-133ae90ab93d">
