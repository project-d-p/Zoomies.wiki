```.proto
message Vec3 {
    double x = 1;
    double y = 2;
    double z = 3;
}

enum State {
    STATE_UNSPECIFIED = 0;
    STATE_STAND = 1;
    STATE_RUN = 2;
    STATE_SIT = 3;
}

// client->server
message Movement {
    string player_id = 1; // 플레이어의 id
    Vec3 orientation = 2; // 플레이어의 바라보는 방향
    Vec3 progess_vector = 3; // 플레이어의 진행 방향
    State state = 4;
    string timestamp = 5;
}

// server->client
message PlayerPosition {
    string player_id = 1;
    Vec3 position = 2;
    Vec3 orientation = 3;
    State state = 4;
    string timestamp = 5;
}

message Message {
    oneof message_type {
	Movement movement = 1;
	PlayerPosition player_position = 2;
    }
}

//matching Server -> game Server
syntax = "proto3";

package matching;

service MatchingService {
  rpc CreateChannel(Empty) returns (ChannelResponse);
  rpc AttachPlayer(RequestLaunch) returns (ResponseLaunch);
}

message Empty {
}

message ChannelResponse {
  string channel_id = 1;
  string udp_ip = 2;
  string udp_port = 3; 
  string tcp_ip = 4;
  string tcp_port = 5; 
}

message RequestLaunch {
  repeated string player_token = 1;
  string channel_id = 2;
}

message ResponseLaunch {
  int32 status = 1;
}

// matching Server <- gamer Server
syntax = "proto3";

package roommanagement;

// 서비스 정의
service RoomManagementService {
  // Room 정보를 리셋하고 결과를 반환
  rpc ResetRoom (ResetRoomRequest) returns (ResetRoomResponse);
}

// Room 리셋 요청 메시지
message ResetRoomRequest {
  string roomId = 1; // 처리할 Room ID
}

// Room 리셋 응답 메시지
message ResetRoomResponse {
  bool success = 1; // 처리 성공 여부
}

```