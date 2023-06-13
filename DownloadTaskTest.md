import org.junit.Before;
import org.junit.Rule;
import org.junit.Test;
import org.mockito.Mock;
import org.mockito.junit.MockitoJUnit;
import org.mockito.junit.MockitoRule;
import org.junit.rules.ExpectedException;

import java.io.InputStream;
import java.net.HttpURLConnection;
import java.net.URL;

import okhttp3.mockwebserver.MockResponse;
import okhttp3.mockwebserver.MockWebServer;

import static org.junit.Assert.assertEquals;
import static org.mockito.Mockito.when;

public class DownloadTaskTest {

    @Rule
    public MockitoRule mockitoRule = MockitoJUnit.rule();

    @Rule
    public ExpectedException thrown = ExpectedException.none();

    @Mock
    private HttpURLConnection mockConnection;

    private MockWebServer server;

    private DownloadTask downloadTask;

    @Before
    public void setUp() throws Exception {
        server = new MockWebServer();
        server.start();

        downloadTask = new DownloadTask();  // Assuming DownloadTask has a default constructor
    }

    @Test
    public void testDownloadUrl() throws Exception {
        String testResponse = "Test response";
        server.enqueue(new MockResponse().setBody(testResponse));

        URL testUrl = server.url("/").url();
        String result = downloadTask.downloadUrl(testUrl);

        assertEquals(testResponse, result);
    }

    @Test
    public void testDownloadUrlError() throws Exception {
        server.enqueue(new MockResponse().setResponseCode(HttpURLConnection.HTTP_BAD_REQUEST));

        URL testUrl = server.url("/").url();

        thrown.expect(IOException.class);
        thrown.expectMessage("HTTP error code: " + HttpURLConnection.HTTP_BAD_REQUEST);
        
        downloadTask.downloadUrl(testUrl);
    }

    @Test
    public void testReadStream() throws Exception {
        String testString = "Test string";
        InputStream testStream = new ByteArrayInputStream(testString.getBytes(StandardCharsets.UTF_8));

        String result = downloadTask.readStream(testStream, 500);

        assertEquals(testString, result);
    }

    @After
    public void tearDown() throws Exception {
        server.shutdown();
    }
}
