## Swagger API Test Script 
**Api_test_Method.rb** --> This ruby file contain all the method to run the test scenario in** Api_test.rb **

### Example Methods contain in Api_test_Method.rb  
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