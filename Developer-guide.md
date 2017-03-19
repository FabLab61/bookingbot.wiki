# General guidelines

https://metacpan.org/pod/distribution/perl/pod/perlstyle.pod

https://metacpan.org/pod/distribution/Perl-Tidy/bin/perltidy

https://metacpan.org/pod/distribution/perl/pod/perlootut.pod

https://metacpan.org/pod/distribution/perl/pod/perlobj.pod

# Particular guidelines

It's good idea to always pass arguments to new class or function as named hashes if arguments > 2.
Named params are always better

So don't do like this (_InstructorFSMController.pm_)

```perl
sub new {
	my ($class, $user,
		$chat_id, $api,
		$instructors, $resources, $recordtimeparser) = @_;

	my $self = $class->SUPER::new($chat_id, $api); # init instance of parent class (BaseFSMController)
	$self->{instructor} = $instructors->name($user->{id});
	$self->{resources} = $resources;
	$self->{recordtimeparser} = $recordtimeparser;
	$self->{log} = Log->new("instructorfsmcontroller");

	$self;
}
```


So call of this method will be

```perl
InstructorFSMController->new(
			$user,
			$chat_id,
			$self->{api},
			$self->{instructors},
			$self->{resources},
			$self->{recordtimeparser}));
}
```