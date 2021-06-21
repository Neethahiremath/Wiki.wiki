controller:



```


@ExtendWith(SpringExtension.class)
@WebMvcTest(className.class)

```

add mvc autowiring

```
  @Autowired private MockMvc mvc;

```
add @MockBean for other dependent services

```
    @Test
    void testBadReq() throws Exception {
        String myReq = Resources.toString(Resources.getResource("test-requests/test.json"),
                Charsets.UTF_8);
        doNothing().when(service).method(any(), any());

        this.mvc.perform(post("/test").characterEncoding(Charsets.UTF_8.displayName())
                .contentType(MediaType.APPLICATION_JSON).content(myReq)).andExpect(status().is(400));
    }


```


power mock:

```

@RunWith(PowerMockRunner.class)
@PrepareForTest(WelcomeUtil.class)
public class PowermockStaticMethodTest {

    @Test
    public void shouldMockStaticMethodTest() {
        final String value = "Guten Tag John";

        mockStatic(WelcomeUtil.class);

        when(WelcomeUtil.generateWelcome("John")).thenReturn(value);

        assertEquals("Guten Tag John", WelcomeUtil.generateWelcome("John"));
    }
}

```

https://frontbackend.com/java/how-to-mock-static-methods-with-mockito