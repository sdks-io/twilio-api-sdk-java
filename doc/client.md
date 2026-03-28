
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| basicAuthCredentials | [`BasicAuthCredentials`](auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |

The API client can be initialized as follows:

```java
import com.twilio.accounts.Environment;
import com.twilio.accounts.TwilioApIsClient;
import com.twilio.accounts.authentication.BasicAuthModel;
import com.twilio.accounts.exceptions.ApiException;
import com.twilio.accounts.http.response.ApiResponse;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        TwilioApIsClient client = new TwilioApIsClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .basicAuthCredentials(new BasicAuthModel.Builder(
                    "BasicAuthUserName",
                    "BasicAuthPassword"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## Twilio APIsClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Apis

| Name | Description | Return Type |
|  --- | --- | --- |
| `getAccountsV1AuthTokenPromotionApi()` | Provides access to AccountsV1AuthTokenPromotion controller. | `AccountsV1AuthTokenPromotionApi` |
| `getAccountsV1AwsApi()` | Provides access to AccountsV1Aws controller. | `AccountsV1AwsApi` |
| `getAccountsV1BulkConsentsApi()` | Provides access to AccountsV1BulkConsents controller. | `AccountsV1BulkConsentsApi` |
| `getAccountsV1BulkContactsApi()` | Provides access to AccountsV1BulkContacts controller. | `AccountsV1BulkContactsApi` |
| `getAccountsV1MessagingGeopermissionsApi()` | Provides access to AccountsV1MessagingGeopermissions controller. | `AccountsV1MessagingGeopermissionsApi` |
| `getAccountsV1PublicKeyApi()` | Provides access to AccountsV1PublicKey controller. | `AccountsV1PublicKeyApi` |
| `getAccountsV1SafelistApi()` | Provides access to AccountsV1Safelist controller. | `AccountsV1SafelistApi` |
| `getAccountsV1SecondaryAuthTokenApi()` | Provides access to AccountsV1SecondaryAuthToken controller. | `AccountsV1SecondaryAuthTokenApi` |
| `getChatV3ChannelApi()` | Provides access to ChatV3Channel controller. | `ChatV3ChannelApi` |
| `getConversationsV1AddressConfigurationApi()` | Provides access to ConversationsV1AddressConfiguration controller. | `ConversationsV1AddressConfigurationApi` |
| `getConversationsV1BindingApi()` | Provides access to ConversationsV1Binding controller. | `ConversationsV1BindingApi` |
| `getConversationsV1ConfigurationApi()` | Provides access to ConversationsV1Configuration controller. | `ConversationsV1ConfigurationApi` |
| `getConversationsV1ConversationApi()` | Provides access to ConversationsV1Conversation controller. | `ConversationsV1ConversationApi` |
| `getConversationsV1ConversationWithParticipantsApi()` | Provides access to ConversationsV1ConversationWithParticipants controller. | `ConversationsV1ConversationWithParticipantsApi` |
| `getConversationsV1CredentialApi()` | Provides access to ConversationsV1Credential controller. | `ConversationsV1CredentialApi` |
| `getConversationsV1DeliveryReceiptApi()` | Provides access to ConversationsV1DeliveryReceipt controller. | `ConversationsV1DeliveryReceiptApi` |
| `getConversationsV1MessageApi()` | Provides access to ConversationsV1Message controller. | `ConversationsV1MessageApi` |
| `getConversationsV1NotificationApi()` | Provides access to ConversationsV1Notification controller. | `ConversationsV1NotificationApi` |
| `getConversationsV1ParticipantApi()` | Provides access to ConversationsV1Participant controller. | `ConversationsV1ParticipantApi` |
| `getConversationsV1ParticipantConversationApi()` | Provides access to ConversationsV1ParticipantConversation controller. | `ConversationsV1ParticipantConversationApi` |
| `getConversationsV1RoleApi()` | Provides access to ConversationsV1Role controller. | `ConversationsV1RoleApi` |
| `getConversationsV1ServiceApi()` | Provides access to ConversationsV1Service controller. | `ConversationsV1ServiceApi` |
| `getConversationsV1UserApi()` | Provides access to ConversationsV1User controller. | `ConversationsV1UserApi` |
| `getConversationsV1UserConversationApi()` | Provides access to ConversationsV1UserConversation controller. | `ConversationsV1UserConversationApi` |
| `getConversationsV1WebhookApi()` | Provides access to ConversationsV1Webhook controller. | `ConversationsV1WebhookApi` |
| `getNotifyV1BindingApi()` | Provides access to NotifyV1Binding controller. | `NotifyV1BindingApi` |
| `getNotifyV1CredentialApi()` | Provides access to NotifyV1Credential controller. | `NotifyV1CredentialApi` |
| `getNotifyV1NotificationApi()` | Provides access to NotifyV1Notification controller. | `NotifyV1NotificationApi` |
| `getNotifyV1ServiceApi()` | Provides access to NotifyV1Service controller. | `NotifyV1ServiceApi` |
| `getTaskrouterV1ActivityApi()` | Provides access to TaskrouterV1Activity controller. | `TaskrouterV1ActivityApi` |
| `getTaskrouterV1EventApi()` | Provides access to TaskrouterV1Event controller. | `TaskrouterV1EventApi` |
| `getTaskrouterV1TaskApi()` | Provides access to TaskrouterV1Task controller. | `TaskrouterV1TaskApi` |
| `getTaskrouterV1TaskChannelApi()` | Provides access to TaskrouterV1TaskChannel controller. | `TaskrouterV1TaskChannelApi` |
| `getTaskrouterV1TaskQueueApi()` | Provides access to TaskrouterV1TaskQueue controller. | `TaskrouterV1TaskQueueApi` |
| `getTaskrouterV1TaskQueueBulkRealTimeStatisticsApi()` | Provides access to TaskrouterV1TaskQueueBulkRealTimeStatistics controller. | `TaskrouterV1TaskQueueBulkRealTimeStatisticsApi` |
| `getTaskrouterV1TaskQueueCumulativeStatisticsApi()` | Provides access to TaskrouterV1TaskQueueCumulativeStatistics controller. | `TaskrouterV1TaskQueueCumulativeStatisticsApi` |
| `getTaskrouterV1TaskQueueRealTimeStatisticsApi()` | Provides access to TaskrouterV1TaskQueueRealTimeStatistics controller. | `TaskrouterV1TaskQueueRealTimeStatisticsApi` |
| `getTaskrouterV1TaskQueueStatisticsApi()` | Provides access to TaskrouterV1TaskQueueStatistics controller. | `TaskrouterV1TaskQueueStatisticsApi` |
| `getTaskrouterV1TaskQueuesStatisticsApi()` | Provides access to TaskrouterV1TaskQueuesStatistics controller. | `TaskrouterV1TaskQueuesStatisticsApi` |
| `getTaskrouterV1TaskReservationApi()` | Provides access to TaskrouterV1TaskReservation controller. | `TaskrouterV1TaskReservationApi` |
| `getTaskrouterV1WorkerApi()` | Provides access to TaskrouterV1Worker controller. | `TaskrouterV1WorkerApi` |
| `getTaskrouterV1WorkerChannelApi()` | Provides access to TaskrouterV1WorkerChannel controller. | `TaskrouterV1WorkerChannelApi` |
| `getTaskrouterV1WorkerReservationApi()` | Provides access to TaskrouterV1WorkerReservation controller. | `TaskrouterV1WorkerReservationApi` |
| `getTaskrouterV1WorkerStatisticsApi()` | Provides access to TaskrouterV1WorkerStatistics controller. | `TaskrouterV1WorkerStatisticsApi` |
| `getTaskrouterV1WorkersCumulativeStatisticsApi()` | Provides access to TaskrouterV1WorkersCumulativeStatistics controller. | `TaskrouterV1WorkersCumulativeStatisticsApi` |
| `getTaskrouterV1WorkersRealTimeStatisticsApi()` | Provides access to TaskrouterV1WorkersRealTimeStatistics controller. | `TaskrouterV1WorkersRealTimeStatisticsApi` |
| `getTaskrouterV1WorkersStatisticsApi()` | Provides access to TaskrouterV1WorkersStatistics controller. | `TaskrouterV1WorkersStatisticsApi` |
| `getTaskrouterV1WorkflowApi()` | Provides access to TaskrouterV1Workflow controller. | `TaskrouterV1WorkflowApi` |
| `getTaskrouterV1WorkflowCumulativeStatisticsApi()` | Provides access to TaskrouterV1WorkflowCumulativeStatistics controller. | `TaskrouterV1WorkflowCumulativeStatisticsApi` |
| `getTaskrouterV1WorkflowRealTimeStatisticsApi()` | Provides access to TaskrouterV1WorkflowRealTimeStatistics controller. | `TaskrouterV1WorkflowRealTimeStatisticsApi` |
| `getTaskrouterV1WorkflowStatisticsApi()` | Provides access to TaskrouterV1WorkflowStatistics controller. | `TaskrouterV1WorkflowStatisticsApi` |
| `getTaskrouterV1WorkspaceApi()` | Provides access to TaskrouterV1Workspace controller. | `TaskrouterV1WorkspaceApi` |
| `getTaskrouterV1WorkspaceCumulativeStatisticsApi()` | Provides access to TaskrouterV1WorkspaceCumulativeStatistics controller. | `TaskrouterV1WorkspaceCumulativeStatisticsApi` |
| `getTaskrouterV1WorkspaceRealTimeStatisticsApi()` | Provides access to TaskrouterV1WorkspaceRealTimeStatistics controller. | `TaskrouterV1WorkspaceRealTimeStatisticsApi` |
| `getTaskrouterV1WorkspaceStatisticsApi()` | Provides access to TaskrouterV1WorkspaceStatistics controller. | `TaskrouterV1WorkspaceStatisticsApi` |
| `getVerifyV2ServiceApi()` | Provides access to VerifyV2Service controller. | `VerifyV2ServiceApi` |
| `getVerifyV2VerificationApi()` | Provides access to VerifyV2Verification controller. | `VerifyV2VerificationApi` |
| `getVerifyV2VerificationCheckApi()` | Provides access to VerifyV2VerificationCheck controller. | `VerifyV2VerificationCheckApi` |
| `getSmsApi()` | Provides access to Sms controller. | `SmsApi` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getBasicAuthCredentials()` | The credentials to use with BasicAuth. | [`BasicAuthCredentials`](auth/basic-authentication.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

