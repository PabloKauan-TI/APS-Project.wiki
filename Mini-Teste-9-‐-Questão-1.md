[Clique Aqui](https://mermaid.ink/svg/pako:eNqdVt9v4zYM_lcMPeUwp2jaNGmCosCQrkCB2x6Wu3sY8sLIbCJMlgxJDu7WtX_7KNtxZCtJr_ODf5AiRX76SPqFcZ0hmzMuwdoHARsD-UoldFWS5KtFk7zUEn_d3cHaOgPc3d8fpE_KJSI7fC-dEWqTKJ1jJLR6bfCoJgMHD_gHWC5yVE5HC3jxHMkwByHjTVBtoRsfcI7W9mOGDAefDsK11hJBJTuQpDOL4vmM9lfvUA-8IyV2KIOVOy2yBL9zWQoziOSZcGAeINN2ECCVRgilp5BJA0TSDhLH91oYzFBxAaLdsVqddvBqbF9XKmTAQktYa0PRdojgs86BrHkp4bihFBQrhkYLMLTdVie8eTlq-Chkjv29jtDLCVfKmCWF0VnptIn5hZZTvKCPkOB3oUQO7x9UvWfa3yuN9kj7vt9hRw-DJVEL9DkQapSe_T3KdEvnZYQ-WmEH4Wdh3duCAhQG3uhIqhd7BoNgy7S3VYeq_VQJEeJg43_wMSAas3NI-G8KqlfvqszRhBDUiNrq0V2K1lF-cZ3zLRJRf6u0Udh5mfV1vdCf1Mb4DnEu9n2R8PoZlkqdd3Ms7-bR6RQLnRehTTehL5gX-rPIhcMPH0ZTv2cyqli1T_0tEc1bwKsHXa4l-i6qzRftQPZigExwoRWYvZdBi-TeWz9sg7ne4QcMOEjfuMw3H0SEggW584yts43UUuRFrO5h9Q1VBv8DqJ_gRnPWOTqd9ah8ElRbrmk9miqswc-Oqg1Sdf-JEqjHCf0oFChOdDyV85JSosESZj1shUJRsZD5QVf9XJR064FSU_yt4rjGgDm_bNA9NW4Gn_ae-6ejNxBn4icOkmJZ-4yP_Cw-4Ee9b4N2-2GMugt9glShp8KggVIxOZi6EdYVbHf_DofhbI5UIWn2TBoO79sarjVNN6kVdceZJ4W2thTRgsfDrGkbgZe3xda1bMWV8zCcriZscB3NMmhxdTVFng7iE0HsyeeXfG2ZFkqbBA9mK8VSRrODfpAy-jOuuLxibouUPJvTK_X9v1dspV5pHdD0X_5QnM2dKTFlRpebLZs_g7T0VRbUj7H5rW6lBai_tO58s_kL-87mV9PZxfhyMhlPple3N6ObScp-sPntxc3V6PJ6dD2dTWaz6eX0NWX_VA5GF9e34_HN9HIyu55NR5PR-PU_HQWqrg) para acessar o diagrama.

### Exemplo da Classe Sistema no modelo singleton.

class Sistema {

    private static Sistema instance;
    User user;
    List<Sessao> sessoes;

    // Construtor privado
    private Sistema(user, sessoes) {
        this.user = user;
        this.sessoes = sessoes;
    }

    // Método que retorna a única instância da classe
    public static Sistema getInstance(user, sessoes) {
        if (instance == null) {
            instance = new Sistema(user, sessoes);
        }
        return instance;
    }

    void logar() { ... }
    void carregarSessoes() { ... }
    void submeterVenda() { ... }
    void acessarDash() { ... }
    void gerarRelatorioFinanceiro() { ... }
    void gerarListaDeSessoes() { ... }
    void promoverColaborador() { ... }
}
