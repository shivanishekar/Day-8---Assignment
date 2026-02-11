2. Draw a State Transition Diagram and State Transition Table for Product search and Add to cart
answer:
State Transition Testing verifies how the system behaves when it moves from one state to another based on user actions.
->**Product Search & Add to Cart**
   
   .Homepage
   .Search Results Displayed
   .Products Selected
   .Product Added to cart
   .Cart Page
   
->**State Transition Diagram**

[Home Page]                                      
     |                                                                                                           
     | Enter product & click search
     v
[Search Results]
     |
     | Click product
     v
[Product Details Page]
     |
     | Click Add to Cart
     v
[Product Added to Cart]
     |
     | View Cart
     v
[Cart Page]

-> **State Transition Table**
**Current State	               Action	                       Next State	                Output**
Home Page	           Enter valid product & Search	         Search Results	    Product list displayed
Home Page            Enter invalid product & Search     	 No Results	             Error message
Search Results	         Click product	                   Product Details	  Product info displayed
Product Details	        Click Add to Cart                	 Product Added	          Success message
Product Added	          Click View Cart	                   Cart Page	        Product shown in cart

   


