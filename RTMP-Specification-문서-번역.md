# 1. Introduction

> Adobe’s Real Time Messaging Protocol (RTMP) provides a bidirectional message multiplex service over a reliable stream transport, such as TCP [RFC0793], intended to carry parallel streams of video, audio, and data messages, with associated timing information, between a pair of communicating peers.  Implementations typically assign different priorities to different classes of messages, which can effect the order in which messages are enqueued to the underlying stream transport when transport capacity is constrained. 
This memo describes the syntax and operation of the Real Time Messaging Protocol.

`Adobe의 실시간 메시징 프로토콜(RTMP)은 신뢰성 있는 스트림 전송(예: TCP [RFC0793])을 통해 이루어지는 양방향 메시지 멀티플렉스 서비스를 제공하며, 이는 통신하는 두 피어 간에 비디오, 오디오 및 데이터 메시지의 병렬 스트림과 연관된 타이밍 정보를 전달하기 위한 것입니다. 구현체들은 일반적으로 메시지의 다른 클래스에 대해 다른 우선순위를 할당하며, 이는 전송 용량이 제한될 때 기본 스트림 전송에 메시지가 인큐될 순서에 영향을 미칠 수 있습니다.
이 문서는 실시간 메시징 프로토콜(RTMP)의 구문과 동작에 대한 설명을 제공합니다.`

## 1.1 Terminology

> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this memo are to be interpreted as described in [RFC2119].

`이 메모에서 사용된 "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", 그리고 "OPTIONAL"이라는 주요 용어는 [RFC2119]에 설명된 대로 해석되어야 합니다.` 

* [RFC2119](https://datatracker.ietf.org/doc/html/rfc2119)
  * 다음은 CHAT GPT의 설명
  * RFC 2119는 "Key words for use in RFCs to Indicate Requirement Levels"라는 제목의 문서로, IETF (Internet Engineering Task Force)에서 작성된 문서들에서 사용되는 용어에 대한 표준화된 해석을 제공합니다. 이 문서에서 정의된 키워드는 주로 요구 사항의 정도를 나타냅니다. 아래는 주요 키워드에 대한 설명입니다:
    * **MUST (or REQUIRED)**: 절대적으로 필요한 조건을 나타냅니다.
    * **MUST NOT (or SHALL NOT)**: 절대적으로 금지되어야 하는 조건을 나타냅니다.
    * **SHOULD (or RECOMMENDED)**: 권장되는 조건을 나타냅니다. 특별한 상황에서 무시할 수 있는 경우도 있지만, 신중한 고려가 필요합니다.
    * **SHOULD NOT (or NOT RECOMMENDED)**: 피하는 것이 권장되는 조건을 나타냅니다. 특별한 상황에서 허용될 수 있지만, 주의가 필요합니다.
    * **MAY (or OPTIONAL)**: 선택 사항을 나타냅니다. 이 키워드가 사용된 경우 선택 사항으로 간주됩니다.
  * 이 키워드들은 표준화된 방식으로 문서를 작성하여 표준화된 의사소통과 상호 운용성을 촉진하기 위해 사용됩니다. 이 RFC는 IETF 문서에서 일관된 용어 사용을 촉진하여 오해나 모호성을 방지하고, 각 용어가 어떻게 해석되어야 하는지에 대한 일반적인 가이드라인을 제공합니다.

# 2. Contibutors

>  Rajesh Mallipeddi, formerly of Adobe Systems, was the original editor of this specification, and provided most of its original text. Mohit Srivastava of Adobe Systems contributed to the development of this specification.

`Rajesh Mallipeddi는 Adobe Systems의 이전 구성원으로, 이 명세서의 원래 편집자이며 대부분의 초기 텍스트를 제공했습니다. Adobe Systems의 Mohit Srivastava는 이 명세서의 개발에 기여했습니다.`


# 3. Definitions
> Payload: The data contained in a packet, for example audio samples or compressed video data.  The payload format and interpretation are beyond the scope of this document. 

`패킷에 포함된 데이터로, 예를 들면 오디오 샘플이나 압축된 비디오 데이터 등이 있습니다. 페이로드의 형식과 해석은 이 문서의 범위를 벗어납니다.`

> Packet: A data packet consists of fixed header and payload data. Some underlying protocols may require an encapsulation of the packet to be defined.

`데이터 패킷은 고정 헤더와 페이로드 데이터로 구성됩니다. 어떤 기본 프로토콜은 패킷의 캡슐화를 정의할 수 있습니다.`

> Port: The "abstraction that transport protocols use to distinguish among multiple destinations within a given host computer. TCP/IP protocols identify ports using small positive integers."  The transport selectors (TSEL) used by the OSI transport layer are equivalent to ports.

`"주어진 호스트 컴퓨터 내에서 여러 목적지를 구별하기 위해 전송 프로토콜이 사용하는 추상화입니다. TCP/IP 프로토콜은 작은 양의 양의 정수를 사용하여 포트를 식별합니다." OSI 전송 계층에서 사용되는 전송 선택기(TSEL)는 포트와 동등합니다.`


> Transport address: The combination of a network address and port that identifies a transport-level endpoint, for example an IP address and a TCP port.  Packets are transmitted from a source transport address to a destination transport address.

`네트워크 주소와 포트를 결합하여 전송 수준의 엔드포인트를 식별하는 것으로, 예를 들어 IP 주소와 TCP 포트가 있습니다. 패킷은 소스 전송 주소에서 대상 전송 주소로 전송됩니다.`

> Message stream: A logical channel of communication in which messages flow.

`메시지가 흐르는 통신의 논리적 채널입니다.`

> Message stream ID: Each message has an ID associated with it to identify the message stream in which it is flowing.

`각 메시지는 해당 메시지가 흐르는 메시지 스트림을 식별하기 위한 ID가 있습니다.`

> Chunk: A fragment of a message.  The messages are broken into smaller parts and interleaved before they are sent over the network. The chunks ensure timestamp-ordered end-to-end delivery of all messages, across multiple streams.

`메시지의 일부로, 메시지는 전송되기 전에 작은 부분으로 나뉘고 교차되어 전송됩니다. 청크는 여러 스트림을 통해 모든 메시지의 타임스탬프 기반의 순차적인 종단 간 전송을 보장합니다.`

> Chunk stream: A logical channel of communication that allows flow of chunks in a particular direction. The chunk stream can travel from the client to the server and reverse.

`특정 방향으로 청크의 흐름을 허용하는 논리적 통신 채널입니다. 청크 스트림은 클라이언트에서 서버로 이동하거나 반대로 이동할 수 있습니다.`

> Chunk stream ID: Every chunk has an ID associated with it to identify the chunk stream in which it is flowing.

`각 청크는 해당 청크가 흐르는 청크 스트림을 식별하기 위한 ID가 있습니다.`

> Multiplexing:  Process of making separate audio/video data into one coherent audio/video stream, making it possible to transmit several video and audio simultaneously.

`별도의 오디오/비디오 데이터를 일관된 오디오/비디오 스트림으로 만드는 프로세스로, 여러 비디오 및 오디오를 동시에 전송할 수 있게 합니다.`

> DeMultiplexing:  Reverse process of multiplexing, in which interleaved audio and video data are assembled to form the original audio and video data.

`Multiplexing의 역 과정으로, 교차로 섞인 오디오 및 비디오 데이터가 원래의 오디오 및 비디오 데이터로 조립됩니다.`

> Remote Procedure Call (RPC):  A request that allows a client or a server to call a subroutine or procedure at the peer end.

`클라이언트 또는 서버가 동료 끝에서 서브루틴이나 프로시저를 호출할 수 있는 요청입니다.`

> Metadata:  A description about the data.  The metadata of a movie includes the movie title, duration, date of creation, and so on.

`데이터에 대한 설명으로, 영화의 메타데이터에는 영화 제목, 지속 시간, 생성 날짜 등이 포함됩니다.`

> Application Instance:  The instance of the application at the server with which the clients connect by sending the connect request.

`서버에서 클라이언트가 연결 요청을 보내는 어플리케이션의 인스턴스입니다.`

> Action Message Format (AMF):  A compact binary format that is used to serialize ActionScript object graphs.  AMF has two versions: AMF 0 [AMF0] and AMF 3 [AMF3].

`ActionScript 객체 그래프를 직렬화하기 위해 사용되는 간결한 이진 형식으로, AMF에는 AMF 0 [AMF0] 및 AMF 3 [AMF3] 두 가지 버전이 있습니다.`
