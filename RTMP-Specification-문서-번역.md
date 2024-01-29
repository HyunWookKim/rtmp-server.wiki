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
