![34gell-rthegy](https://github.com/user-attachments/assets/cb83779a-d2c6-4f81-914a-654de621f6ad)

# Prerequisite:

Add this [3rd party library](https://github.com/muhamed-hassan/java-http-client) into your **pom.xml** of the **client-system**
  - ```
    <dependency>
        <groupId>lib</groupId>
        <artifactId>java-http-client-for-backend</artifactId>
        <version>1.0</version>
    </dependency>
    ```

***

# Use case(s):

Integration with other backend systems via those components {scheduled-jobs, or messaging} in an [asynchronous](https://en.wikipedia.org/wiki/Asynchrony_(computer_programming)) manner.

The example of `backend_client-system` works in a synchronous manner on app startup to demonstrate the validity of Http-client, however it works with scheduled-jobs components or messaging components in action.

***

To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)