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

syntax = "proto3";

package matching;

service MatchingService {
  // TeamPlayers 정보를 전송하고 ServerResponse를 받는 메서드
  rpc SendTeamPlayers(TeamPlayers) returns (ServerResponse);
}

// 팀 정보를 담는 메시지
message TeamPlayers {
  repeated string playerIds = 1;  // 팀에 속한 플레이어의 ID 리스트
}

// 서버 응답 메시지
message ServerResponse {
  string UdpIp = 1;            // UDP_IP 
  string UdpPort = 2;          // UDP_PORT
  string TcpIp = 3;            // TCP_IP 
  string TcpPort = 4;          // TCP_PORT
}


```