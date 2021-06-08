function TechForAll (){ 
  const [TechProfessional, setTechProfessional] = useState ('');
  const handleDreamJob = async (event) => {
      event.preventDefault(); 
      try {
        await dreamJob.auth(developer, project);
        history.push(ROUTES.CAREER);
      } catch (error) {
        setTechProfessional('');
        setError(error.message);
      }
  return (
  <h1> I want to work and create with Dreamers and Tech Leaders </h1>
  );
    };
  
  const [network, setNetwork] = useState({
    techGroup: {
      TechTO: 'Tech Toronto',
      BPTN: 'Black Professional in Tech Network',
      BIT: 'Blacks in Technology',
      OIT: 'Out in Tech',
      QTV: 'Queer Tech Voices',
      WiT: 'Women In Tech'
    }
  });
