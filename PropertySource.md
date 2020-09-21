refer https://www.baeldung.com/spring-yaml-propertysource

use YamlPropertySourceFactory to custom the file reads 

use YamlPropertySourceLoader for reading file and loading to PropertySource 

```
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

@PropertySource(value = "file:${Path}", factory = YamlPropertySourceFactory.class)
@Configuration
@ConfigurationProperties("read")
```
yml:

Path: /x/y/z

we can use YamlPropertiesFactoryBean to read yml files to Property and create PropertySource

```
@PropertySource(factory = YamlPropertySourceFactory.class, value = "classpath: config/${file.config}.yml")


@Override
	public PropertySource<?> createPropertySource(@Nullable String name, EncodedResource resource) throws IOException
	{
		YamlPropertiesFactoryBean factory = new YamlPropertiesFactoryBean();
		factory.setResources(resource.getResource());
		factory.afterPropertiesSet();
		String sourceName = name != null ? name : resource.getResource().getFilename();
		return new PropertiesPropertySource(sourceName, factory.getObject());
	}
```