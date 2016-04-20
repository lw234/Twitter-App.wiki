##Playstation Test Script for GB store 
**Method_for_gb.rb** --> This ruby file contain the methods that use to run the test Script in **Playstation_Script_for_gb.rb**
##Playstation Test Script for multiple countries 
**Method_for_eu.rb** --> This ruby file contain the methods that use to run the test Script in **Playstation_Script_for_eu.rb**
### Example Methods contain in Method_for_gb.rb and Method_for_eu.rb 
	def browse_through_carousel 
		for i in 0..5
		elements = @driver.find_element(:class, "owl-next").click
		sleep(4)
		@wait.until {elements = @driver.find_element(:class, "owl-next")}
		#save_and_open_page
 		end
 	end 
 	
 	  
 	#Add product to cart from carousel 
 	def add_to_cart_from_carousel 
 		# sliderfirst = @driver.first(:class, "owl-item").find_element(:class, "cta-btn").click
 		sliderfirst = @driver.first(:css, ".owl-item.active").find_element(:class, "cta-btn").click
		@wait.until {elements = @driver.find_element(:css, ".product_add.active-product").find_element(:css, "a").click}
		sleep(2) 
	end
	# Click on "Add to Cart button" 
	def add_product_btn
		@wait.until {elements = @driver.find_element(:css, ".product_add.active-product").find_element(:css, "a").click} 
	end 
	#Browse through the filter by product dropdown list under Playstation Brand tab 
	def filter_by_product  
		for i in 1..4
		@driver.find_elements(:class => "filter-select")[0].click
		sleep(3)
		@driver.find_elements(:class => "sub-filter" )[0].find_elements(:css => "li")[i].click
		sleep(4) 
		@driver.execute_script "window.scrollBy(0,30000)"
		end 
	end 