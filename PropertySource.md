refer https://www.baeldung.com/spring-yaml-propertysource

use YamlPropertySourceFactory to custom the file reads 
ex:

@Configuration
@Component
public class YamlPropertySourceFactory extends DefaultPropertySourceFactory {
    public YamlPropertySourceFactory() {
    }

    public PropertySource createPropertySource(String name, EncodedResource resource) throws IOException {
        List<PropertySource<?>> propertySourceList = new YamlPropertySourceLoader().load(resource.getResource().getFilename(), resource.getResource());
        return !propertySourceList.isEmpty() ? propertySourceList.iterator().next() : super.createPropertySource(name, resource);
    }


and use it with Configuration

@PropertySource(value = "file:${credentialsPath}", factory = YamlPropertySourceFactory.class)
@Configuration
@ConfigurationProperties("read")