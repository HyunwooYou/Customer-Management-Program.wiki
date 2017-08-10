## Implement Search Function

### 1. Model Code  

- jj
        
	@Data
        public class SearchNameForm {

        	@NotNull
        	@Size(min = 1, max = 30)
        	private String search;
        }

***
### 2. Controler Code  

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
