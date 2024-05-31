To set up a backend for a chat application using Go and Firebase, you'll need to manage Firebase for user authentication and real-time data with Firestore, while using Go to handle your server logic. Here’s a step-by-step guide to achieve this:

### 1. Setting Up Firebase

1. **Create a Firebase Project**: Go to the [Firebase Console](https://console.firebase.google.com/), create a new project, and enable Firestore and Firebase Authentication.

2. **Get Firebase SDK Credentials**: 
   - Go to Project Settings > Service accounts.
   - Generate a new private key and download the JSON file.

### 2. Set Up Go Project

**Initialize the Go module:**

```sh
go mod init your_project_name
```

**Install necessary packages:**

```sh
go get firebase.google.com/go
go get golang.org/x/net/context
go get google.golang.org/api/option
go get github.com/gorilla/mux
go get github.com/gorilla/websocket
```

### 3. Configure Firebase in Go

Create a file `firebase.go` to initialize Firebase:

```go
package main

import (
	"context"
	"log"

	firebase "firebase.google.com/go"
	"google.golang.org/api/option"
)

var app *firebase.App

func initFirebase() {
	ctx := context.Background()
	conf := &firebase.Config{
		ProjectID: "your-project-id",
	}
	opt := option.WithCredentialsFile("path/to/your/serviceAccountKey.json")

	var err error
	app, err = firebase.NewApp(ctx, conf, opt)
	if err != nil {
		log.Fatalf("error initializing app: %v\n", err)
	}
}
```

### 4. Authentication with Firebase

Create a file `auth.go` to handle user authentication:

```go
package main

import (
	"context"
	"log"
	"net/http"

	"firebase.google.com/go/auth"
	"github.com/gorilla/mux"
)

var client *auth.Client

func initAuth() {
	ctx := context.Background()
	var err error
	client, err = app.Auth(ctx)
	if err != nil {
		log.Fatalf("error getting Auth client: %v\n", err)
	}
}

func verifyIDToken(w http.ResponseWriter, r *http.Request) {
	idToken := r.Header.Get("Authorization")
	if idToken == "" {
		http.Error(w, "Authorization header missing", http.StatusUnauthorized)
		return
	}

	token, err := client.VerifyIDToken(context.Background(), idToken)
	if err != nil {
		http.Error(w, "Invalid token", http.StatusUnauthorized)
		return
	}

	w.Write([]byte("Hello, " + token.UID))
}

func main() {
	initFirebase()
	initAuth()

	r := mux.NewRouter()
	r.HandleFunc("/verifyToken", verifyIDToken).Methods("GET")

	log.Println("Server started on :8080")
	log.Fatal(http.ListenAndServe(":8080", r))
}
```

### 5. Real-time Chat with Firestore

Create a file `chat.go` to handle real-time chat:

```go
package main

import (
	"context"
	"log"
	"net/http"
	"time"

	"cloud.google.com/go/firestore"
	"github.com/gorilla/websocket"
)

var firestoreClient *firestore.Client

func initFirestore() {
	ctx := context.Background()
	var err error
	firestoreClient, err = app.Firestore(ctx)
	if err != nil {
		log.Fatalf("error getting Firestore client: %v\n", err)
	}
}

type Message struct {
	Username  string    `json:"username"`
	Message   string    `json:"message"`
	Room      string    `json:"room"`
	Timestamp time.Time `json:"timestamp"`
}

var upgrader = websocket.Upgrader{
	CheckOrigin: func(r *http.Request) bool {
		return true
	},
}

func handleConnections(w http.ResponseWriter, r *http.Request) {
	ws, err := upgrader.Upgrade(w, r, nil)
	if err != nil {
		log.Fatal(err)
	}
	defer ws.Close()

	for {
		var msg Message
		err := ws.ReadJSON(&msg)
		if err != nil {
			log.Printf("error: %v", err)
			break
		}
		msg.Timestamp = time.Now()
		_, _, err = firestoreClient.Collection("rooms").Doc(msg.Room).Collection("messages").Add(context.Background(), msg)
		if err != nil {
			log.Printf("error adding message: %v", err)
		}
	}
}

func main() {
	initFirebase()
	initAuth()
	initFirestore()

	r := mux.NewRouter()
	r.HandleFunc("/ws", handleConnections)

	log.Println("Server started on :8080")
	log.Fatal(http.ListenAndServe(":8080", r))
}
```

### 6. Client-Side Integration

On the client side, you can use Firebase for authentication and Firestore for real-time updates. Here’s an example using React Native:

**Install necessary packages:**

```sh
npm install @react-native-firebase/app @react-native-firebase/auth @react-native-firebase/firestore
npm install @react-native-websocket/react-native-websocket
```

**Firebase configuration:**

```javascript
import firebase from '@react-native-firebase/app';
import auth from '@react-native-firebase/auth';
import firestore from '@react-native-firebase/firestore';

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};

if (!firebase.apps.length) {
  firebase.initializeApp(firebaseConfig);
}
```

**Example Chat Component:**

```javascript
import React, { useState, useEffect } from 'react';
import { View, TextInput, Button, FlatList, Text } from 'react-native';
import firestore from '@react-native-firebase/firestore';
import auth from '@react-native-firebase/auth';
import WebSocket from 'react-native-websocket';

const ChatRoom = ({ route }) => {
  const { roomId } = route.params;
  const [messages, setMessages] = useState([]);
  const [text, setText] = useState('');
  const user = auth().currentUser;

  useEffect(() => {
    const unsubscribe = firestore()
      .collection('rooms')
      .doc(roomId)
      .collection('messages')
      .orderBy('timestamp', 'asc')
      .onSnapshot(querySnapshot => {
        const messages = querySnapshot.docs.map(doc => doc.data());
        setMessages(messages);
      });

    return () => unsubscribe();
  }, [roomId]);

  const handleSend = () => {
    if (text.length > 0) {
      const message = {
        username: user.email,
        message: text,
        room: roomId,
        timestamp: new Date(),
      };
      setMessages([...messages, message]);

      const ws = new WebSocket('ws://your-server-address:8080/ws');
      ws.onopen = () => {
        ws.send(JSON.stringify(message));
        setText('');
      };
      ws.onclose = () => {
        console.log('WebSocket connection closed');
      };
      ws.onerror = (error) => {
        console.log('WebSocket error: ', error);
      };
    }
  };

  return (
    <View>
      <FlatList
        data={messages}
        renderItem={({ item }) => (
          <Text>{item.username}: {item.message}</Text>
        )}
        keyExtractor={(_, index) => index.toString()}
      />
      <TextInput
        value={text}
        onChangeText={setText}
        placeholder="Type your message"
      />
      <Button title="Send" onPress={handleSend} />
    </View>
  );
};

export default ChatRoom;
```

This setup gives you a robust backend using Go for handling WebSocket connections and Firebase for authentication and real-time data with Firestore. Let me know if you need more details or assistance on any specific part!