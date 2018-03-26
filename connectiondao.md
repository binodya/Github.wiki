package lk.com.model.util;

import java.io.Serializable;
import java.util.Collection;
import java.util.List;
import java.util.Map;
import java.util.ResourceBundle;
import java.util.Set;

import org.apache.log4j.Logger;
import org.hibernate.Query;
import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.Transaction;
import org.hibernate.exception.ConstraintViolationException;
import org.hibernate.exception.GenericJDBCException;

import lk.com.model.exception.RecordAlreadyExistException;
import lk.com.model.exception.RecordNotDeletedException;
import lk.com.model.exception.RecordNotFoundException;
import lk.com.model.exception.RecordNotSavedException;

public abstract class ConnectionDao implements Serializable {

	/**
	 * 
	 */
	private static final long serialVersionUID = -461210978501362135L;
	private SessionFactory sessionFactory;
	private static final Logger log = Logger.getLogger(ConnectionDao.class);
	protected static ResourceBundle res = ResourceBundle.getBundle("app-config");

	public SessionFactory getSessionFactory() {
		return sessionFactory;
	}

	public void setSessionFactory(SessionFactory sessionFactory) {
		this.sessionFactory = sessionFactory;
	}

	@SuppressWarnings("unchecked")
	protected <T> List<T> findAll(Class<T> clas) throws RecordNotFoundException {
		Session session = sessionFactory.openSession();
		Transaction tx = null;
		try {
			tx = session.beginTransaction();

			List<T> tempList = session.createCriteria(clas).list();
			tx.commit();
			return tempList;
		} catch (GenericJDBCException e) {
			log.error(e);

			if (tx != null)
				tx.rollback();
			throw new RecordNotFoundException(e.getMessage());
		} catch (RuntimeException e) {
			log.error(e);

			if (tx != null)
				tx.rollback();
			throw new RecordNotFoundException(e.getMessage());
		} finally {
			if (session != null) {
				session.clear();
				session.close();
			}
		}
	}

	@SuppressWarnings("unchecked")
	protected <T> List<T> excuteQuery(String strQuery,
			Map<String, Object> params, Class<T> type)
			throws RecordNotFoundException {
		Session session = sessionFactory.openSession();
		Transaction tx = null;
		try {
			tx = session.beginTransaction();

			Query query = session.createQuery(strQuery);
			if (params != null && !params.isEmpty()) {
				Set<String> keySet = params.keySet();
				for (String key : keySet) {
					Object tempObj = params.get(key);
					if (tempObj instanceof List)
						query.setParameterList(key, (Collection) tempObj);
					else
						query.setParameter(key, tempObj);
				}
			}
			List<T> tempList = query.list();
			tx.commit();
			return tempList;
		} catch (RuntimeException e) {
			log.error(e);
			log.error("Doing the Second Attempt ");
			session = sessionFactory.openSession();
			tx = null;
			try {
				tx = session.beginTransaction();

				Query query = session.createQuery(strQuery);
				if (params != null && !params.isEmpty()) {
					Set<String> keySet = params.keySet();
					for (String key : keySet) {
						Object tempObj = params.get(key);
						if (tempObj instanceof List)
							query.setParameterList(key, (Collection) tempObj);
						else
							query.setParameter(key, tempObj);
					}
				}
				List<T> tempList = query.list();
				tx.commit();
				return tempList;
			} catch (RuntimeException e1) {
				log.error(e1);
				log.error("Falied at second attempt");
				if (tx != null)
					tx.rollback();
				throw new RecordNotFoundException();
			}
		} finally {
			if (session != null) {
				session.clear();
				session.close();
			}
		}
	}
	
	protected <T> List<T> excuteQuery(String strQuery,
			Map<String, Object> params, Class<T> type,int maxResults)
					throws RecordNotFoundException {
		Session session = sessionFactory.openSession();
		Transaction tx = null;
		try {
			tx = session.beginTransaction();
			
			Query query = session.createQuery(strQuery);
			if (params != null && !params.isEmpty()) {
				Set<String> keySet = params.keySet();
				for (String key : keySet) {
					Object tempObj = params.get(key);
					if (tempObj instanceof List)
						query.setParameterList(key, (Collection) tempObj);
					else
						query.setParameter(key, tempObj);
				}
			}
			query.setMaxResults(maxResults);
			List<T> tempList = query.list();
			tx.commit();
			return tempList;
		} catch (RuntimeException e) {
			log.error(e);
			log.error("Doing the Second Attempt ");
			session = sessionFactory.openSession();
			tx = null;
			try {
				tx = session.beginTransaction();
				
				Query query = session.createQuery(strQuery);
				if (params != null && !params.isEmpty()) {
					Set<String> keySet = params.keySet();
					for (String key : keySet) {
						Object tempObj = params.get(key);
						if (tempObj instanceof List)
							query.setParameterList(key, (Collection) tempObj);
						else
							query.setParameter(key, tempObj);
					}
				}
				List<T> tempList = query.list();
				tx.commit();
				return tempList;
			} catch (RuntimeException e1) {
				log.error(e1);
				log.error("Falied at second attempt");
				if (tx != null)
					tx.rollback();
				throw new RecordNotFoundException();
			}
		} finally {
			if (session != null) {
				session.clear();
				session.close();
			}
		}
	}

	@SuppressWarnings("unchecked")
	protected <T> T findEntityById(Class<T> type, Object key)
			throws RecordNotFoundException {
		Session session = sessionFactory.openSession();
		Transaction tx = null;
		try {
			tx = session.beginTransaction();

			T tempEntity = ((T) session.get(type, (Serializable) key));
			tx.commit();
			return tempEntity;
		} catch (RuntimeException e) {
			log.error(e);

			if (tx != null)
				tx.rollback();
			throw new RecordNotFoundException();
		} finally {
			if (session != null) {
				session.clear();
				session.close();
			}
		}
	}

	protected <T> T persist(Object object, Class<T> objType)
			throws RecordNotSavedException, RecordAlreadyExistException {
		Session session = sessionFactory.openSession();
		Transaction tx = null;
		try {
			tx = session.beginTransaction();

			Serializable serial = session.save(object);
			@SuppressWarnings("unchecked")
			T persistObj = (T) session.load(objType, serial);
			tx.commit();
			return persistObj;
		} catch (ConstraintViolationException e) {
			log.error(e);
			if (tx != null)
				tx.rollback();
			throw new RecordAlreadyExistException();
		} catch (RuntimeException e) {
			log.error(e);

			if (tx != null)
				tx.rollback();
			throw new RecordNotSavedException();
		} finally {
			if (session != null) {
				session.clear();
				session.close();
			}
		}
	}

	@SuppressWarnings("unchecked")
	protected <T> T update(Object obj, Class<?> type)
			throws RecordNotSavedException, RecordAlreadyExistException {
		Session session = sessionFactory.openSession();
		Transaction tx = null;
		try {
			tx = session.beginTransaction();
			T updateObj = ((T) session.merge(type.getName(), obj));
			tx.commit();
			return updateObj;
		} catch (ConstraintViolationException e) {
			log.error(e);
			if (tx != null)
				tx.rollback();
			throw new RecordAlreadyExistException();
		} catch (RuntimeException e) {
			log.error(e);

			if (tx != null)
				tx.rollback();
			throw new RecordNotSavedException();
		} finally {
			if (session != null) {
				session.clear();
				session.close();
			}
		}
	}

	protected void delete(Class<?> clsType, Object key)
			throws RecordNotDeletedException {
		Session session = sessionFactory.openSession();
		Transaction tx = null;
		try {
			tx = session.beginTransaction();

			Object temp = session.get(clsType, (Serializable) key);
			session.delete(clsType.getName(), temp);
			tx.commit();
		} catch (RuntimeException e) {
			log.error(e);

			if (tx != null)
				tx.rollback();
			throw new RecordNotDeletedException();
		} finally {
			if (session != null) {
				session.clear();
				session.close();
			}
		}
	}

	protected void excuteDeleteQuery(String strQuery, Map<String, Object> params)
			throws RecordNotFoundException {
		Session session = sessionFactory.openSession();
		Transaction tx = null;
		try {
			tx = session.beginTransaction();

			Query query = session.createQuery(strQuery);
			if (params != null && !params.isEmpty()) {
				Set<String> keySet = params.keySet();
				for (String key : keySet) {
					Object tempObj = params.get(key);
					if (tempObj instanceof List)
						query.setParameterList(key, (Collection) tempObj);
					else
						query.setParameter(key, tempObj);
				}
			}
			query.executeUpdate();
			tx.commit();

		} catch (RuntimeException e) {
			log.error(e);

			if (tx != null)
				tx.rollback();
			throw new RecordNotFoundException();
		} finally {
			if (session != null) {
				session.clear();
				session.close();
			}
		}
	}
}
