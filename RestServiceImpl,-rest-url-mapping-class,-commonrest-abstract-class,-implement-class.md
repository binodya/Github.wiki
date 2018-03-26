@RestController
public class RestRoleFunctionServiceImpl implements RoleFunctionService {
@Override
	// @ExceptionHandler({FunctionNotFoundException.class})
	@RequestMapping(value = REST_CONTROLLER_URL.FIND_ALL_FUNCTIONS, method = RequestMethod.POST)
	public @ResponseBody ResponseDTO findAllFunction(
			@RequestBody boolean hasPermission)
			throws FunctionNotFoundException {

		ResponseDTO result = new ResponseDTO();

		try {
			result.setListFunctions(functionDao.findAllFunction());
			result.setSuccess(true);
			return result;
		} catch (RecordNotFoundException e) {
			log.error(e);

			result.setErrorMessage(e.getMessage());
		} catch (DatabaseConnectionException e) {
			log.error(e);

			result.setErrorMessage(e.getMessage());
		}
		result.setSuccess(false);
		return result;
	}
}

public class REST_CONTROLLER_URL {
	public static final String CRM_CUSTOMER_SEARCH = "/customerSearch";
	public static final String CRM_CUSTOMER_REGISTRATION = "/customerRegistration";

	public static final String SEARCH_WALLET_BY_ALIAS = "/searchWalletByAlias";
	public static final String SEARCH_PROFILE_BY_ALIAS = "/searchProfileByAlias";
	
	public static final String FIND_MENUS_BY_USERNAME = "/findMenuByUsername";
	public static final String FIND_SERVICE_CHARGE = "/findServiceCharge";
}

-----------------------------rest template
package lk.inova.controller.util;

import java.util.ResourceBundle;
public abstract class CommonServiceManager {

	protected String CONTEXT_PATH = "";

	@Autowired
	protected RestTemplate restTemplate;

	public CommonServiceManager() {
		CONTEXT_PATH = ResourceUtil.getAppConfigValue("lk.inova.rest.url", false);
	}
	public RestTemplate getRestTemplate() {
		return restTemplate;
	}

	public void setRestTemplate(RestTemplate restTemplate) {
		this.restTemplate = restTemplate;
	}
}

@RestController
public class CommonServiceImpl extends CommonServiceManager implements
		CommonService,Serializable {

	/**
	 * 
	 */
	private static final long serialVersionUID = -383982473355385119L;

	@RequestMapping(value = REST_CONTROLLER_URL.FIND_PAYGO_SERVICE, method = RequestMethod.POST)
	public @ResponseBody ResponseDTO findPayGoService(
			@RequestBody RequestDTO requestDTO)
			throws PayGoServiceNotAvailableException {
		ResponseDTO responseDTO;
		try {
			responseDTO = restTemplate.postForObject(CONTEXT_PATH
					+ REST_CONTROLLER_URL.FIND_PAYGO_SERVICE, requestDTO,
					ResponseDTO.class);
		} catch (ResourceAccessException e) {
			e.printStackTrace();
			responseDTO = new ResponseDTO();
			responseDTO.setPayGoServicePattern("500");
			return responseDTO;
		}

		return responseDTO;
	}