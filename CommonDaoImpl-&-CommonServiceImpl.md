package lk.com.model.dao.impl;

import java.util.ResourceBundle;

import org.springframework.stereotype.Repository;

import lk.com.model.dao.CommonDao;
import lk.com.model.entity.Users;
import lk.com.model.exception.RecordAlreadyExistException;
import lk.com.model.exception.RecordNotSavedException;
import lk.com.model.util.ConnectionDao;

@Repository
public class CommonDaoImpl extends ConnectionDao implements CommonDao{
	
	/**
	 * 
	 */
	protected static ResourceBundle res = ResourceBundle.getBundle("app-config");
	private static final long serialVersionUID = 1L;

	@Override
	public Users saveUser(Users user) throws RecordNotSavedException, RecordAlreadyExistException{
		return persist(user, Users.class);
	}

}


@Service
public class CommonServiceImpl implement CommonService{
	
	@Autowired
	private CommonDao commonDao;

	public Users createUser(Users user){
		Users newUser = new Users();
		try {
			newUser = commonDao.saveUser(user);
		} catch (RecordNotSavedException e) {
			e.printStackTrace();
		} catch (RecordAlreadyExistException e) {
			e.printStackTrace();
		}
		return newUser;
	}
}