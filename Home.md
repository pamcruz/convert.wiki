Welcome to the convert wiki!


	private static String convertObjectToStringInJSONFormat(Object value) {		
		try {
			
			return getObjectMapper().writeValueAsString(value);
		} catch (IOException e) {
			throw new RuntimeException("Erro convertendo objeto para o formato JSON", e);
		}
	}

	private static <T> String convertObjectToStringInXMLFormat(T t, Class<T> valueType) {
		try {
			
			JAXBContext context = JAXBContext.newInstance(valueType);
			Marshaller marshaller = context.createMarshaller();
			marshaller.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, Boolean.FALSE);
			StringWriter writer = new StringWriter();
			marshaller.marshal(t, writer);

			return writer.toString();			
		} catch (JAXBException e) {
			throw new RuntimeException("Erro convertendo objeto para o formato XML", e);
		}
	}

	private static <T> T convertContentInJSONFormatToObject(String content, Class<T> valueType) {
		try {
			
			return getObjectMapper().readValue(content, valueType);			
		} catch (IOException e) {
			throw new RuntimeException("Erro convertendo conteúdo para um objeto", e);
		}
	}

	private static ObjectMapper getObjectMapper() {
		return new ObjectMapper();
	}