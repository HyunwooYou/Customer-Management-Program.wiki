## Implement Search Function

### 1. Model Class   

lombok을 사용한 코드 간결화 
        
	@Data
        public class SearchNameForm {

        	@NotNull
        	@Size(min = 1, max = 30)
        	private String search;
        }

***
### 2. Controller Class  

SearchNameForm을 통한 사용자 이름 전달 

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

### 3. Repository Class  

Query 수행 부분 

        public interface CustomerRepository extends JpaRepository<Customer, Integer>{
	        @Query("SELECT x FROM Customer x ORDER BY x.id desc")
        	List<Customer> findAllOrderId();	
	
	        @Query("SELECT x FROM Customer x WHERE x.name = :name ORDER BY x.id desc")
        	List<Customer> findUser(@Param("name") String name);
		
        } 