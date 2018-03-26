package lk.com.model.util;



public class CryptoBean {

	private boolean urlEncrypted;
	private boolean usernameEncrypted;
	private boolean passwordEncrypted;
	private String url;
	private String username;
	private String password;

	@SuppressWarnings("unused")
	private void init() {

		if (urlEncrypted) {
		
		}
		if (usernameEncrypted) {
			
		}
		if (passwordEncrypted) {
			
		}
	}

	public boolean isUrlEncrypted() {
		return urlEncrypted;
	}

	public void setUrlEncrypted(boolean urlEncrypted) {
		this.urlEncrypted = urlEncrypted;
	}

	public boolean isUsernameEncrypted() {
		return usernameEncrypted;
	}

	public void setUsernameEncrypted(boolean usernameEncrypted) {
		this.usernameEncrypted = usernameEncrypted;
	}

	public boolean isPasswordEncrypted() {
		return passwordEncrypted;
	}

	public void setPasswordEncrypted(boolean passwordEncrypted) {
		this.passwordEncrypted = passwordEncrypted;
	}

	public String getUrl() {
		return url;
	}

	public void setUrl(String url) {
		this.url = url;
	}

	public String getUsername() {
		return username;
	}

	public void setUsername(String username) {
		this.username = username;
	}

	public String getPassword() {
		return password;
	}

	public void setPassword(String password) {
		this.password = password;
	}

}

package lk.com.model.exception;

public class DatabaseConnectionException extends Exception {

	/**
	 * 
	 */
	private static final long serialVersionUID = -1037730744520492212L;

}

RecordAlreadyExistException
RecordNotDeletedException
RecordNotFoundException
RecordNotSavedException
