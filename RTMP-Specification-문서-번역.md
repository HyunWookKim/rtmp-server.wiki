# 1. Introduction

> Adobe’s Real Time Messaging Protocol (RTMP) provides a bidirectional message multiplex service over a reliable stream transport, such as TCP [RFC0793], intended to carry parallel streams of video, audio, and data messages, with associated timing information, between a pair of communicating peers.  Implementations typically assign different priorities to different classes of messages, which can effect the order in which messages are enqueued to the underlying stream transport when transport capacity is constrained. 
This memo describes the syntax and operation of the Real Time Messaging Protocol.

`Adobe의 실시간 메시징 프로토콜(RTMP)은 신뢰성 있는 스트림 전송(예: TCP [RFC0793])을 통해 이루어지는 양방향 메시지 멀티플렉스 서비스를 제공하며, 이는 통신하는 두 피어 간에 비디오, 오디오 및 데이터 메시지의 병렬 스트림과 연관된 타이밍 정보를 전달하기 위한 것입니다. 구현체들은 일반적으로 메시지의 다른 클래스에 대해 다른 우선순위를 할당하며, 이는 전송 용량이 제한될 때 기본 스트림 전송에 메시지가 인큐될 순서에 영향을 미칠 수 있습니다.
이 문서는 실시간 메시징 프로토콜(RTMP)의 구문과 동작에 대한 설명을 제공합니다.`

## 1.1 Terminology

> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this memo are to be interpreted as described in [RFC2119].

`이 메모에서 사용된 "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", 그리고 "OPTIONAL"이라는 주요 용어는 [RFC2119]에 설명된 대로 해석되어야 합니다.` 

* [RFC2119](https://datatracker.ietf.org/doc/html/rfc2119)

