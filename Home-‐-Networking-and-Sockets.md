Welcome to the Networking-and-Sockets wiki!

# A socket is a communication endpoint that allows different computers to communicate with each other over a network


     import socket
     import requests
     from bs4 import BeautifulSoup

     # Function to perform web scraping
     def scrape_website():
         url = 'https://example.com'  # Replace with the URL you want to scrape
         response = requests.get(url)
    
         if response.status_code == 200:
             soup = BeautifulSoup(response.content, 'html.parser')#html.parser' refers to the parser used by BeautifulSoup to parse and navigate through HTML content
             # Extract data - For example, getting the title
             title = soup.title.string#.string attribute is used to extract the text content (the inner text) from a specific HTML element
             return title
         else:
             return "Failed to scrape website"

     # Socket server function
     def server():
         host = '127.0.0.1'
         port = 12345 # above 1023 is usually available

         server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
     #AF_INET: It stands for Address Family - Internet. It's used to indicate that the socket will be used for IPv4 communication.
     #IPv4 (Internet Protocol version 4) is a protocol used for identifying and routing network packets across the Internet.
     
     #SOCK_STREAM: It represents the type of communication and specifies a streaming socket. It indicates that the socket will use a reliable, 
     two-way, connection-based communication. 
    
         server_socket.bind((host, port))
# When you bind a socket using the bind() method in Python, you provide a tuple containing both the IP address and the port number.
     #This tuple simply represents the address and port separately, allowing the socket to listen on the specified IP address ('127.0.0.1') and port (12345)
    
         server_socket.listen(1) #1 specifies the maximum number of queued connections that the socket is willing to accept.
         print("Server listening on port:", port)

         while True:
             conn, addr = server_socket.accept()#is used to accept an incoming connection on a listening socket
      #This new socket (conn) is dedicated to communicating with the specific client. All communication with that client will be done through this socket. 
      #addr: This is the address of the client that initiated the connection
        
             print("Connection from:", addr)
             print("Connection from:", conn)
     # In a server-client model, when a client connects to the server, the server's accept() method returns the client's IP address and a dynamically assigned port number through which the server and client communicate. 
        
             data = conn.recv(1024).decode()
             if data == 'send_data':#a condition that checks if the received message or command from the client is precisely 'send_data
                  scraped_data = scrape_website()#function call scrape_website() that is responsible for scraping or extracting data from a website
                 conn.send(scraped_data.encode())# indicate sending data (scraped_data) over a network connection (conn) after encoding it
             conn.close()

     # Socket client function
     def client():
         host = '127.0.0.1'
         port = 12345

         client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
         client_socket.connect((host, port))

         client_socket.send('send_data'.encode())
         data_received = client_socket.recv(1024).decode()
         print("Received data from server:", data_received)

         client_socket.close()

     if __name__ == '__main__':
         # Start server in a separate thread
         import threading #Threads are separate flows of execution within a process, enabling concurrent operations

         server_thread = threading.Thread(target=server) # calls the function "server()"
      #creates a new thread server_thread that will execute when it starts running. In this case, server refers to the function that likely contains the server logic

# After creating the thread object, you can start it by calling the start() method on the server_thread like "server_thread.start()"
    
         server_thread.start()

         # Delay for server setup
         import time
         time.sleep(2) #is used to pause the execution of the current thread for a specified number of seconds

         # Start client
         client()#  a function call related to the client-side logic of the application.

<img width="1012" alt="Screen Shot 2024-01-14 at 3 10 41 PM" src="https://github.com/mousavibehnam85/Networking-and-Sockets/assets/154640858/1c5deafa-c990-49b7-97d7-689fadf97c54">
