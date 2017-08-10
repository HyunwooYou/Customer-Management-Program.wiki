## Methods involved in elevator movement

### 1. Null
        
	/**
	 * Null
	 */
	public void Null() {  

  	}

***
### 2. Null

        @Controller
        @RequestMapping("customers")
        public class CustomerController {
        
                ...
	
        	// 사용자 검색 
        	@RequestMapping(value="search", method=RequestMethod.POST)
        	String search(@Validated SearchNameForm form, BindingResult result, Model model){		
	        	SearchName search = new SearchName();		
	        	BeanUtils.copyProperties(form, search);
		
	        	List<Customer> customers = customerService.searchName(search);
		        model.addAttribute("customers", customers);
	        	
        		return "customers/list";
        	}
        }
