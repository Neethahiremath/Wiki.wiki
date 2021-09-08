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


for controller test:

```
@WebMvcTest(ClassName.class)
public class ClassNameTest {

    @Autowired
    private MockMvc mvc;

 @Autowired
    private
    Gson gson;


  @Test
    void test() throws Exception {

        mvc.perform(delete("/{mapName}", "123")
                .accept(MediaType.APPLICATION_JSON)
                .content(gson.toJson(Arrays.asList("123,"345")))
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk());
    }



 @Test
    void test() throws Exception {

        mvc.perform(get("/item/{itemNumber}","123")
                .accept(MediaType.APPLICATION_JSON)
                .contentType(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk()).andExpect(MockMvcResultMatchers.content().string("\"Map is empty\""))
                .andExpect(status().isOk());
    }

```

if any security for post call and we need to remove that while checking, we can add the annotation @AutoConfigureMockMvc(addFilters = false)
in test class. 

this will be true by default. set this value to false. 

@AutoConfigureMockMvc(addFilters = false)


