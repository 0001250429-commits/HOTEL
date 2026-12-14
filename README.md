using System;

namespace HotelConfortReservas
{
    class Program
    {
        
        static int[] numerosQuartos = { 101, 102, 103, 104, 105 };
        static string[] hospedes = new string[5]; // Vazio = disponível | Nome = reservado

        static void Main(string[] args)
        {
            // Inicializa todos os quartos como disponíveis (string vazia)
            for (int i = 0; i < hospedes.Length; i++)
            {
                hospedes[i] = "";
            }

            // 1. Tela Inicial
            ExibirTelaInicial();

            int opcao = 0;

            // 7. Laço de Repetição (equivalente ao Repita ... Ate)
            do
            {
                // 2. Menu Principal
                ExibirMenuPrincipal();
                
                // Validação simples para evitar erro caso o usuário digite letras
                if (!int.TryParse(Console.ReadLine(), out opcao))
                {
                    opcao = -1;
                }

                Console.Clear();

                // Estrutura de controle Escolha / Caso (switch / case)
                switch (opcao)
                {
                    case 1:
                        ConsultarQuartos();
                        break;
                    case 2:
                        ReservarQuarto();
                        break;
                    case 3:
                        CancelarReserva();
                        break;
                    case 4:
                        FaleConosco();
                        break;
                    case 5:
                        Console.WriteLine("==========================================");
                        Console.WriteLine("  Obrigado por utilizar o sistema do");
                        Console.WriteLine("  Hotel Confort. Até logo!");
                        Console.WriteLine("==========================================");
                        break;
                    default:
                        Console.WriteLine("[AVISO] Opção inválida! Tente novamente.\n");
                        break;
                }

                if (opcao != 5)
                {
                    Console.WriteLine("\nPressione qualquer tecla para voltar ao menu...");
                    Console.ReadKey();
                    Console.Clear();
                }

            } while (opcao != 5); // Repete até que a opção seja 5 (Sair)
        }

        // 1. Procedimento: Tela Inicial
        static void ExibirTelaInicial()
        {
            Console.WriteLine("==========================================");
            Console.WriteLine("      BEM-VINDO AO HOTEL CONFORT");
            Console.WriteLine("     Sistema Automático de Reservas");
            Console.WriteLine("==========================================\n");
        }

        // 2. Procedimento: Menu Principal
        static void ExibirMenuPrincipal()
        {
            Console.WriteLine("------------- MENU PRINCIPAL -------------");
            Console.WriteLine("1 - Consultar quartos disponíveis");
            Console.WriteLine("2 - Reservar um quarto");
            Console.WriteLine("3 - Cancelar uma reserva");
            Console.WriteLine("4 - Fale Conosco");
            Console.WriteLine("5 - Sair");
            Console.WriteLine("------------------------------------------");
            Console.Write("Escolha uma opção: ");
        }

        // 3. Procedimento: Consultar Quartos
        static void ConsultarQuartos()
        {
            Console.WriteLine("=== STATUS DOS QUARTOS ===");
            bool temDisponivel = false;

            for (int i = 0; i < numerosQuartos.Length; i++)
            {
                if (string.IsNullOrEmpty(hospedes[i]))
                {
                    Console.WriteLine($"- Quarto {numerosQuartos[i]}: [DISPONÍVEL]");
                    temDisponivel = true;
                }
                else
                {
                    Console.WriteLine($"- Quarto {numerosQuartos[i]}: [RESERVADO por {hospedes[i]}]");
                }
            }

            if (!temDisponivel)
            {
                Console.WriteLine("\nTodos os quartos estão ocupados no momento.");
            }
        }

        // 4. Procedimento: Reservar Quarto
        static void ReservarQuarto()
        {
            Console.WriteLine("=== RESERVAR UM QUARTO ===");
            Console.Write("Digite o seu nome completo: ");
            string nome = Console.ReadLine();

            if (string.IsNullOrWhiteSpace(nome))
            {
                Console.WriteLine("[ERRO] O nome não pode ficar em branco.");
                return;
            }

            Console.Write("Digite o número do quarto desejado (101 a 105): ");
            if (int.TryParse(Console.ReadLine(), out int numQuarto))
            {
                int indice = Array.IndexOf(numerosQuartos, numQuarto);

                if (indice == -1)
                {
                    Console.WriteLine($"[ERRO] O Quarto {numQuarto} não existe.");
                }
                else if (!string.IsNullOrEmpty(hospedes[indice]))
                {
                    Console.WriteLine($"[INDISPONÍVEL] O Quarto {numQuarto} já está reservado para {hospedes[indice]}.");
                }
                else
                {
                    hospedes[indice] = nome;
                    Console.WriteLine($"\n[SUCESSO] Reserva confirmada!");
                    Console.WriteLine($"Hóspede: {nome} | Quarto: {numQuarto}");
                }
            }
            else
            {
                Console.WriteLine("[ERRO] Número de quarto inválido.");
            }
        }

        // 5. Procedimento: Cancelar Reserva
        static void CancelarReserva()
        {
            Console.WriteLine("=== CANCELAR RESERVA ===");
            Console.Write("Digite o nome cadastrado na reserva: ");
            string nome = Console.ReadLine();

            Console.Write("Digite o número do quarto para cancelar: ");
            if (int.TryParse(Console.ReadLine(), out int numQuarto))
            {
                int indice = Array.IndexOf(numerosQuartos, numQuarto);

                if (indice == -1)
                {
                    Console.WriteLine($"[ERRO] O Quarto {numQuarto} não existe.");
                }
                else if (string.IsNullOrEmpty(hospedes[indice]))
                {
                    Console.WriteLine($"[AVISO] O Quarto {numQuarto} já se encontra disponível.");
                }
                else if (hospedes[indice].Equals(nome, StringComparison.OrdinalIgnoreCase))
                {
                    hospedes[indice] = ""; // Libera o quarto
                    Console.WriteLine($"\n[SUCESSO] A reserva do Quarto {numQuarto} em nome de {nome} foi cancelada.");
                }
                else
                {
                    Console.WriteLine($"[ERRO] O nome informado não corresponde ao titular da reserva do Quarto {numQuarto}.");
                }
            }
            else
            {
                Console.WriteLine("[ERRO] Número de quarto inválido.");
            }
        }

        // 6. Procedimento: Fale Conosco
        static void FaleConosco()
        {
            Console.WriteLine("=== FALE CONOSCO - SUPORTE HOTEL CONFORT ===");
            Console.WriteLine("Precisa de ajuda? Entre em contato com nossa central:");
            Console.WriteLine("• Telefone / WhatsApp: (31) 3333-4444");
            Console.WriteLine("• E-mail: atendimento@hotelconfort.com.br");
            Console.WriteLine("• Recepção 24h: Ramal 9");
            Console.WriteLine("• Endereço: Av. Principal, 1000 - Centro");
        }
    }
}
