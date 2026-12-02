export default async function handler(req, res) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  const apiKey = process.env.GEMINI_API_KEY;
  if (!apiKey) {
    return res.status(500).json({ error: 'Το κλειδί AI δεν έχει ρυθμιστεί στον server.' });
  }

  try {
    const { gender, occasion, image, mimeType } = req.body;

    const prompt = `Είσαι κορυφαίος, σύγχρονος στυλίστας μόδας και beauty expert. 
    Ο χρήστης είναι: ${gender}. 
    Ετοιμάζεται για: ${occasion}.
    Ανάλυσε τη φωτογραφία και απάντησε ΑΠΟΚΛΕΙΣΤΙΚΑ σε αυστηρή μορφή JSON (χωρίς markdown ticks) με τα εξής πεδία στα Ελληνικά:
    {
      "score": "π.χ. 8.5/10",
      "stars": "από 1 έως 5 αστέρια emoji π.χ. ⭐⭐⭐⭐",
      "verdict": "Σύντομος τίτλος εντύπωσης (μέχρι 6 λέξεις)",
      "outfitCritique": "Αναλυτική στυλιστική κριτική για τα ρούχα, τα χρώματα, τις αναλογίες, τα παπούτσια και συγκεκριμένες διορθώσεις/συμβουλές για να απογειώσει το look.",
      "beautyAdvice": "Εξειδικευμένες συμβουλές για το πρόσωπο, μακιγιάζ (αν είναι γυναίκα) ή περιποίηση/γένια (αν είναι άντρας) και προτάσεις για χτένισμα που ταιριάζουν με το outfit και την περίσταση.",
      "recommendations": [
        {"item": "Όνομα ρούχου, αξεσουάρ ή καλλυντικού που προτείνεις", "brand": "Πραγματική γνωστή μάρκα (π.χ. Zara, Mango, MAC, Sephora, Nike, Massimo Dutti)"},
        {"item": "Δεύτερη πρόταση προϊόντος", "brand": "Γνωστή μάρκα"},
        {"item": "Τρίτη πρόταση (π.χ. άρωμα ή μακιγιάζ)", "brand": "Γνωστή μάρκα"}
      ]
    }`;

    const response = await fetch(`https://googleapis.com{apiKey}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        contents: [{
          parts: [
            { text: prompt },
            { inline_data: { mime_type: mimeType, data: image } }
          ]
        }],
        generationConfig: { response_mime_type: "application/json" }
      })
    });

    const data = await response.json();
    if (data.error) throw new Error(data.error.message);

    const textResult = data.candidates[0].content.parts[0].text;
    const parsedResult = JSON.parse(textResult);

    return res.status(200).json(parsedResult);
  } catch (error) {
    return res.status(500).json({ error: error.message });
  }
}
