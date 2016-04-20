## Swagger API Test Script 
**Api_test_Method.rb** --> This ruby file contain all the method to run the test scenario in** Api_test.rb **

### Example Methods contain in Api_test_Method.rb  
    def Open_Swagger_API_without_key 
	page.driver.browser.manage.window.resize_to(1600,1200)
    @url = 'https://labs.myplaydirect.com/api/docs/#!'
    visit @url
    wait_for_ajax
    sleep(4)
end 
#create a new_cart id 
def Creates_a_new_cart
	#Create a new cart 
	click_link("carts")
	click_link("Creates a new cart")
	page.should have_content("Creates a new cart") 
	# Store_permalink
	fill_in('store', :with => 'shopthewalkingdead')
	fill_in('current_country', :with => 'US')
	page.find('.submit').click
	sleep(4)	
	#checking the response code 
	Invalid_Key_Error()
	page.execute_script "window.scrollBy(0,9000)"
	sleep(3)
	# Checking the response in the response body 
	# if the response body return "Invalid key error", the cart will create
	# if the response body did not return "Invalid key error ", the cart id will be create 
	if page.find('.block.response_body ').text.include? "Invalid key"
			@url = 'https://labs.myplaydirect.com/shopthewalkingdead/api/v1/cart/create.json?current_country=US'
			visit @url
			buffer = open(@url).read
			results = JSON.parse(buffer)
			for i in 0..10
			$cart_id_1 = results["error"][i]
			print $cart_id_1 
			end  
			puts "Cart not Created"
			sleep(5)
			Open_Swagger_API()
			sleep(3)
		else 
			@url = 'https://labs.myplaydirect.com/shopthewalkingdead/api/v1/cart/create.json?current_country=US&key=x'
			visit @url
			buffer = open(@url).read
			results = JSON.parse(buffer)
			# puts results["results"][0].first 
			$cart_id = results["results"][0]["cart_id"]
			puts $cart_id 
			puts "Created a new cart"
			sleep(5)
			Open_Swagger_API()
			sleep(3)
	end 		
end 
#Add an item to a cart 
def Add_item_to_cart 
	click_link("carts")
	sleep(3)
	click_link("Add an item to a cart")
	page.should have_content("Add an item to a cart")
	fill_in('store', :with => 'shopthewalkingdead')
	fill_in('cart_id', :with => $cart_id)
	item_ids = ['30722804','29290538']
	for i in item_ids
	fill_in('item_id', :with => i)
	fill_in('current_country', :with => 'US')
	page.find('.submit').click
	sleep(6)
	#Check if product is Sold Out or In Stock 
	Invalid_Key_Error()
	Product_Sold_Out_Check()
	#checking the response code 

	Checking_Response_Code()
	page.execute_script "window.scrollBy(0,9000)"
	sleep(4)
	end 
	click_link("Add an item to a cart")
	click_link("carts")

end 
#Add item to cart with invalid item id 
def Add_item_to_cart_with_invalid_item_id
	click_link("carts")
	click_link("Add an item to a cart")
	page.should have_content("Add an item to a cart")
	fill_in('store', :with => 'shopthewalkingdead')
	# fill_in('cart_id', :with => 'a566e79aa58ddd761b93e2e636babd5d')
	fill_in('cart_id', :with => $cart_id)
	fill_in('item_id', :with => '111111111111')
	fill_in('current_country', :with => 'US')
	page.find('.submit').click
	sleep(6)
	#check if the Item_ID is valid in the store 
	Check_Item_ID()

	#checking the response code
	Checking_Response_Code()
	page.execute_script "window.scrollBy(0,6000)"
	sleep(3)
	click_link("Add an item to a cart")
	click_link("carts")
	sleep(4)
	
end 