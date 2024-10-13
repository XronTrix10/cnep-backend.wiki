# Indexes for SQL

```sql
-- Indexing on frequently used columns in WHERE, JOIN, and ORDER BY clauses

-- users table
CREATE INDEX idx_users_id ON users(id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);

-- badges table
CREATE INDEX idx_badges_name ON badges(name);
CREATE INDEX idx_badges_id ON badges(id);

-- connections table
CREATE INDEX idx_connections_sender_id ON connections(sender_id);
CREATE INDEX idx_connections_receiver_id ON connections(receiver_id);
CREATE INDEX idx_connections_status ON connections(status);

-- posts table
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_post_type ON posts(post_type);
CREATE INDEX idx_posts_status ON posts(status);
CREATE INDEX idx_posts_assigned_to ON posts(assigned_to);

-- post_reactions table
CREATE INDEX idx_post_reactions_post_id ON post_reactions(post_id);
CREATE INDEX idx_post_reactions_user_id ON post_reactions(user_id);
CREATE INDEX idx_post_reactions_reaction ON post_reactions(reaction);

-- comments table
CREATE INDEX idx_comments_post_id ON comments(post_id);
CREATE INDEX idx_comments_user_id ON comments(user_id);

-- conversations table
CREATE INDEX idx_conversations_user1_id ON conversations(user1_id);
CREATE INDEX idx_conversations_user2_id ON conversations(user2_id);

-- messages table
CREATE INDEX idx_messages_conversation_id ON messages(conversation_id);
CREATE INDEX idx_messages_sender_id ON messages(sender_id);

-- Composite indexing for frequently used column combinations

-- connections table
CREATE INDEX idx_connections_sender_id_receiver_id ON connections(sender_id, receiver_id);

-- posts table
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_user_id_post_type ON posts(user_id, post_type);
CREATE INDEX idx_posts_user_id_status ON posts(user_id, status);

-- post_reactions table
CREATE INDEX idx_post_reactions_post_id_user_id ON post_reactions(post_id, user_id);

-- comments table
CREATE INDEX idx_comments_post_id_user_id ON comments(post_id, user_id);

-- messages table
CREATE INDEX idx_messages_conversation_id_sender_id ON messages(conversation_id, sender_id);

-- notifications table
CREATE INDEX idx_notifications_user_id ON notifications(user_id);
CREATE INDEX idx_notifications_type ON notifications(type);
CREATE INDEX idx_notifications_read ON notifications(read);
CREATE INDEX idx_notifications_created_at ON notifications(created_at);
CREATE INDEX idx_notifications_user_id_read ON notifications(user_id, read);
CREATE INDEX idx_notifications_user_id_created_at ON notifications(user_id, created_at);
```