 CREATE TABLE IF NOT EXISTS messages (
        id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        match_id UUID REFERENCES matches(id) ON DELETE CASCADE,
        sender_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
        content TEXT NOT NULL,
        created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
      );
     
      ALTER TABLE profiles DISABLE ROW LEVEL SECURITY;
      ALTER TABLE access_codes DISABLE ROW LEVEL SECURITY;
      ALTER TABLE likes DISABLE ROW LEVEL SECURITY;
      ALTER TABLE matches DISABLE ROW LEVEL SECURITY;
      ALTER TABLE messages DISABLE ROW LEVEL SECURITY;
     
      DROP POLICY IF EXISTS "public_access" ON profiles;
      CREATE POLICY "public_access" ON profiles FOR ALL USING (true) WITH CHECK (true);
     
      DROP POLICY IF EXISTS "public_access" ON access_codes;
      CREATE POLICY "public_access" ON access_codes FOR ALL USING (true) WITH CHECK (true);
     
      DROP POLICY IF EXISTS "public_access" ON likes;
      CREATE POLICY "public_access" ON likes FOR ALL USING (true) WITH CHECK (true);
    
      DROP POLICY IF EXISTS "public_access" ON matches;
      CREATE POLICY "public_access" ON matches FOR ALL USING (true) WITH CHECK (true);
     
      DROP POLICY IF EXISTS "public_access" ON messages;
      CREATE POLICY "public_access" ON messages FOR ALL USING (true) WITH CHECK (true);

      INSERT INTO storage.buckets (id, name, public)
VALUES ('avatars', 'avatars', true)
ON CONFLICT (id) DO NOTHING;
CREATE POLICY "Public Access Insert" ON storage.objects FOR INSERT WITH CHECK (bucket_id = 'avatars');
CREATE POLICY "Public Access Select" ON storage.objects FOR SELECT USING (bucket_id = 'avatars');
CREATE POLICY "Public Access Update" ON storage.objects FOR UPDATE WITH CHECK (bucket_id = 'avatars');
