package com.mobitel.web.services.impl;

import java.util.Base64;
import java.util.Date;

import org.apache.log4j.Logger;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.util.LinkedMultiValueMap;
import org.springframework.util.MultiValueMap;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.ResourceAccessException;
import org.springframework.web.client.RestTemplate;

import com.google.gson.Gson;
import com.mobitel.common.dto.Response;
import com.mobitel.common.dto.RestRequestDto;
import com.mobitel.common.dto.RestResponseDto;
import com.mobitel.common.exception.ExamServiceNotAvailable;
import com.mobitel.common.util.CommonMessages;
import com.mobitel.common.util.REST_CONTROLLER_URL;
import com.mobitel.common.util.ResourceUtil;
import com.mobitel.web.services.RestDialogExamService;

@RestController
public class RestDialogExamServiceImpl implements RestDialogExamService {

	final static Logger log = Logger.getLogger(RestDialogExamServiceImpl.class);

	@Autowired
	RestTemplate restTemplate;

	protected String CONTEXT_PATH = ResourceUtil.getAppConfigValue("com.dialog.exam.rest.url");

	@RequestMapping(value = REST_CONTROLLER_URL.GET_EXAM_RESULT, method = RequestMethod.POST)
	public @ResponseBody RestResponseDto getExamResult(@RequestBody RestRequestDto restRequestDto) {

		RestResponseDto restResponseDto = new RestResponseDto();
		try {
			//Set parameters
			MultiValueMap<String, String> parameters = new LinkedMultiValueMap<String, String>();
			parameters.add("user", CommonMessages.REST_PARA_USER);
			parameters.add("password", "mob@Ex456");
			parameters.add("action", CommonMessages.REST_PARA_ACTION);
			parameters.add("transactionId", restRequestDto.getRequest().getTransactionId());
			parameters.add("indexNo", restRequestDto.getRequest().getIndexNo());
			parameters.add("requestedTime", restRequestDto.getRequest().getRequestedTime());
			parameters.add("examType", restRequestDto.getRequest().getExamType());
			parameters.add("examYear", restRequestDto.getRequest().getExamYear());

			HttpHeaders headers = new HttpHeaders();
			headers.setContentType(MediaType.APPLICATION_FORM_URLENCODED);
			HttpEntity<MultiValueMap<String, String>> entity = new HttpEntity<MultiValueMap<String, String>>(parameters,
					headers);

			//log
			log.warn("INFO(To Dialog API) parameter List: " + parameters);

			//--------------------------- starting time --------------------------------------------
			Date startTime = new Date();
			//call REST API
			String responseString = restTemplate
					.postForObject(CONTEXT_PATH + REST_CONTROLLER_URL.DIALOG_EXAM_RESULT_REST, entity, String.class);
			
			Date endTime = new Date();
			long timediff = endTime.getTime() - startTime.getTime();
			//---------------------------- end time--------------------------------------------------
			//log
			log.warn("INFO(From Dialog API): dialog api response for transaction id "
					+ restRequestDto.getRequest().getTransactionId() + ": " + responseString+" Request and response time difference: "+timediff+" milliseconds");
			
			//convert to Response object
			Gson g = new Gson();
			Response response = g.fromJson(responseString, Response.class);

			restResponseDto.setResponse(response);
			restResponseDto.setSuccess(true);
		} catch (ResourceAccessException e) {
			e.printStackTrace();
			log.error(e);
			restResponseDto.setSuccess(false);
		}
		return restResponseDto;
	}
}
