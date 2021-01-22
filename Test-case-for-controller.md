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