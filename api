const { createClient } = require('@supabase/supabase-js');

const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_KEY
);

module.exports = async (req, res) => {
  res.setHeader('Access-Control-Allow-Origin', '*');
  const { data, error } = await supabase.from('game_config').select('*');
  if (error) return res.status(500).json({ error: error.message });

  const config = {};
  for (const row of data) config[row.key] = row.value;
  res.status(200).json(config);
};
